## Aggregato e persistenza
Dato che questa wiki non vuole essere un manuale completo sui concetti in questione, ci limiteremo a chiamare il Modello, Aggregato e a ricordarci che l'Aggregato, in quanto tale, è la sorgente dei nostri eventi di dominio; un client chiederà all'Aggregato `User` di creare un nuovo utente, richiesta che comporterà non solo la creazione dell'istanza, ma anche del relativo evento, `UserCreated`.

```php
class BroadwayUsers extends EventSourcingRepository implements Users
{
    public function add(User $user): void
    {
        parent::save($user);
    }
}

class User extends EventSourcedAggregateRoot
{
    public static function crea(
            UserId $userId, 
            string $name, 
            string $surname, 
            string $email, 
            DateTimeImmutable $regDate
    ): self
    {
        $user = new self();

        $user->apply(new UserCreated($userId, $name, $surname, $email, $regDate));

        return $user;
    }
}

$user = User::create($userId, $name, $surname, $email, $registrationDate);

$users->add($user);
```

## Serializzazione degli eventi

Quando chiediamo a Broadway di persistere un Aggregato, l'`EventSourcingRepository` prende dall'aggregato tutti gli eventi non ancora committati e chiede alla specifica implementazione dell'Event Store di serializzarli per poi salvarli nell'implementazione scelta dell'Event Store. Ad esempio, nel caso nel caso di [DBALEventStore](https://github.com/broadway/event-store-dbal):

```php
private function insertMessage(Connection $connection, DomainMessage $domainMessage): void
{
    $data = [
        'uuid' => $this->convertIdentifierToStorageValue((string) $domainMessage->getId()),
        'playhead' => $domainMessage->getPlayhead(),
        'metadata' => json_encode($this->metadataSerializer->serialize($domainMessage->getMetadata())),
        'payload' => json_encode($this->payloadSerializer->serialize($domainMessage->getPayload())),    // <-----
        'recorded_on' => $domainMessage->getRecordedOn()->toString(),
        'type' => $domainMessage->getType(),
    ];

    $connection->insert($this->tableName, $data);
}
```

Quando si istanzia l'`EventSourcingRepository` è necessario iniettare un serializzatore (`$this->payloadSerializer`) che nel caso dell'implementazione di default di Broadway si tratta di `SimpleInterfaceSerializer` che implementa l'interfaccia `Broadway\Serializer`. `SimpleInterfaceSerializer` non fa altro che chiamare sull'evento da serializzare il metodo `Broadway\Serializer::serialize($object): array` o `Broadway\Serializer::deserialize(array $serializedObject)` nel caso si tratti di lettura dall'Event Store dove è necessario ricreare l'evento a partire dal payload.

Concentriamoci per ora sul metodo `Broadway\Serializer::serialize($object): array` che, come si legge dalla firma, ritorna un array che successivamente viene convertito in json grazie alla funzione `json_encode()` di PHP.

## Implementazione della proposta
È proprio sul serializzatore che questa libreria interviene. L'idea è quella di decorare il serializzare nativo di Broadway aggiungendogli la capacità di criptare e decriptare (sensibilizzare e desensibilizzare) i payload degli eventi, o meglio le sue chiavi, in base a 2 strategie che vedremo successivamente, `Whole strategy` e `Partial strategy`. Alla creazione di un nuovo aggregato quindi, verrà generata una chiave specifica che verrà utilizzata per criptare e decriptare.
## Aggregato
Dato che questa wiki non vuole essere un manuale completo ai concetti in questione, ci limiteremo a chiamare il Modello, Aggregato e a ricordarci che l'Aggregato, in quanto tale, è la sorgente dei nostri eventi di dominio; un client chiederà all'aggregato `User` di creare un nuovo utente, richiesta che comporterà non solo la creazione dell'istanza, ma anche del relativo evento, `UserCreated`.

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

Quando chiediamo a Broadway di persistere un Aggregato, l'`EventSourcingRepository` prende dall'aggregato tutti gli eventi non ancora committati e chiede alla specifica implementazione dell'Event Store di serializzarli per poi salvarli nell'implementazione scelta dell'Event Store. Ad esempio, nel caso nel caso di [DBALEventStore](https://github.com/broadway/event-store-dbal):

```php
private function insertMessage(Connection $connection, DomainMessage $domainMessage): void
{
    $data = [
        'uuid' => $this->convertIdentifierToStorageValue((string) $domainMessage->getId()),
        'playhead' => $domainMessage->getPlayhead(),
        'metadata' => json_encode($this->metadataSerializer->serialize($domainMessage->getMetadata())),
        'payload' => json_encode($this->payloadSerializer->serialize($domainMessage->getPayload())),
        'recorded_on' => $domainMessage->getRecordedOn()->toString(),
        'type' => $domainMessage->getType(),
    ];

    $connection->insert($this->tableName, $data);
}
```
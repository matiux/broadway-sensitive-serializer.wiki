# Moduli della libreria
La libreria è composta da 2 Moduli, `DataManager` e `Serializer`

# Data Manager
Il modulo `DataManager` si occupa della criptazione e decriptazione dei dati, della creazione delle `AGGREGATE_KEY` e dell'orchestrazione delle logiche inerenti la sensibilizzazione e desensibilizzazione degli eventi.

### [SensitiveDataManager](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Service/SensitiveDataManager.php)
È l'interfaccia per i servizi di criptazione e decriptazione di stringhe. Chiede l'implementazione dei metodi `encrypt` e `decrypt`, nei quali implementare la propria logica concreta. L'interfaccia mette anche a disposizione la costante pubblica [`SensitiveDataManager::IS_SENSITIZED_INDICATOR`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Service/SensitiveDataManager.php#L9) che viene utilizzata come prefisso nelle stringhe criptate al fine di capire se una stringa è in chiaro o no. Questa verifica la si può fare con il tool [`SensitiveTool::isSensitized(string $data): bool`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Service/SensitiveTool.php#L17).

La libreria mette a disposizione un'implementazione di questa interfaccia che strutta l'algoritmo AES256: [`AES256SensitiveDataManager`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Infrastructure/Domain/Service/AES256SensitiveDataManager.php)

### [KeyGenerator](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Service/KeyGenerator.php)
È l'interfaccia per i servizi di creazione delle `AGGREGATE_KEY`. Chiede l'implementazione del metodo `generate`.

La libreria mette a disposizione un'implementazione di questa interfaccia basta su openssl: [`OpenSSLKeyGenerator`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Infrastructure/Domain/Service/OpenSSLKeyGenerator.php)

### [AggregateKeys](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Aggregate/AggregateKeys.php)
È l'interfaccia per il repository che si occupa della persistenza della `AGGREGATE_KEY` attraverso il Modello [`AggregateKey`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Aggregate/AggregateKey.php). Chiede l'implementazione dei metodi `add`, `withAggregateId` e `update`. 

È disponibile un'implementazione basata su DBAL installando la libreria [Broadway Sensitive Serializer DBAL](https://github.com/matiux/broadway-sensitive-serializer-dbal).

# Serializer

### [BroadwaySerializerDecorator](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/BroadwaySerializerDecorator.php)
È la classe astratta che rappresenta il decoratore del serializzatore originale di Broadway. Implementa l'interfaccia [`Broadway\Serializer\Serializer`](https://github.com/broadway/broadway/blob/master/src/Broadway/Serializer/Serializer.php) e dipende da un oggetto [`Broadway\Serializer\Serializer`](https://github.com/broadway/broadway/blob/master/src/Broadway/Serializer/Serializer.php).

### [SensitiveSerializer](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/SensitiveSerializer.php)
È il serializzatore concreto implementato dalla libreria. Estende [`BroadwaySerializerDecorator`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/BroadwaySerializerDecorator.php) e dipende da un oggetto [`Broadway\Serializer\Serializer`](https://github.com/broadway/broadway/blob/master/src/Broadway/Serializer/Serializer.php) (si può passare il serializzatore Broadway standard, [`SimpleInterfaceSerializer`](https://github.com/broadway/broadway/blob/master/src/Broadway/Serializer/SimpleInterfaceSerializer.php)) e da un oggetto [`SensitizerStrategy`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/SensitizerStrategy.php).

# Strategie di sensibilizzazione
La libreria mette a disposizioni due diverse tipologie di sensibilizzazione dei payload degli aventi, Whole e Custom.

## Whole Strategy
La strategia Whole ha come scopo quello di criptare tutte le chiavi del payload dell'evento ad eccezione dell id dell'aggregato e la data di emissione dell'evento.

```json
{
    "class": "SensitiveUser\\User\\Domain\\Event\\UserRegistered",
    "payload": {
        "email": "#-#OFLfN9XDKtWrmCmUb6mhY0Iz2V6wtam0pcqs6vDJFRU=:bxQo+zXfjUgrD0jHuht0mQ==",
        "id": "b0fce205-d816-46ac-886f-06de19236750",
        "name": "#-#EXWLg\/JANMK\/M+DmlpnOyQ==:bxQo+zXfjUgrD0jHuht0mQ==",
        "occurred_at": "2022-01-08T14:25:13.483+00:00",
        "surname": "#-#2Iuofg4NKKPLAG2kdJrbmQ==:bxQo+zXfjUgrD0jHuht0mQ=="
    }
}
```

La classe di riferimento per questa strategia è [`WholePayloadSensitizer`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/WholePayloadStrategy/WholePayloadSensitizer.php). Mentre la classe client della strategia è [`WholePayloadSensitizer`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/WholePayloadStrategy/WholePayloadSensitizerStrategy.php). Questa classe dipende da `WholePayloadSensitizer` e dal [registro WholePayloadSensitizerRegistry](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/WholePayloadStrategy/WholePayloadSensitizerRegistry.php) che deve essere inizializzato con un `class-string[]` contenete la lista dei FQCN (Full Qualified Class Name) degli eventi che si vogliono rendere soggetti alla criptazione. Questo implica quindi che non tutti gli eventi saranno criptati, ma lo si potrà scegliere in modo selettivo popolando il registro.


### Esclusione delle chiavi

La chiave `id` può essere configurata in fase di creazione della strategia tramite l'attributo [`WholePayloadSensitizer::$excludedIdKey`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/WholePayloadStrategy/WholePayloadSensitizer.php#L33). Allo Stesso modo è possibile indicare una lista di chiavi che si vogliono escludere dalla criptazione tramite l'attributo [`WholePayloadSensitizer::$excludedKeys`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/WholePayloadStrategy/WholePayloadSensitizer.php#L32)

**Run Whole Strategy example**
[example/WholeStrategy](example/WholeStrategy)
```shell
./dc up -d
./dc enter
php example/WholeStrategy/example.php
```

## Partial Strategy
La strategia Partial, probabilmente la più conveniente, prevede la criptazione selettiva e parametrizzata di un payload. Sarà sufficiente passare al registro [PartialPayloadSensitizerRegistry](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PartialStrategy/PartialPayloadSensitizerRegistry.php) un array con gli eventi che si vogliono mettere sotto criptazione e per ogni evento, indicare le chiavi:

```php
$events = [
   MyEvent::class => ['email', 'surname'],
   MySecondEvent::class => ['address'],
];

new PartialPayloadSensitizerRegistry($events);
```
**Run Partial Strategy example**
[example/PartialStrategy](example/PartialStrategy)
```shell
./dc up -d
./dc enter
php example/PartialStrategy/example.php
```


## Custom Strategy

La strategia Custom prevede la creazione di specifici `Sensitizer` al fine di sensibilizzare solo una parte del payload in base alle esigenze. Questi Sensitizers estendono la classe astratta [`PayloadSensitizer`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PayloadSensitizer.php) che implica l'implementazione dei metodi [`PayloadSensitizer::generateSensitizedPayload(string $decryptedAggregateKey): array`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PayloadSensitizer.php#L101) e [`PayloadSensitizer::generateDesensitizedPayload(string $decryptedAggregateKey): array`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PayloadSensitizer.php#L122).

Una volta definiti i Sensitizers vanno usati per inizializzare il [`registro CustomPayloadSensitizerRegistry`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/CustomPayloadStrategy/CustomPayloadSensitizerRegistry.php#L17) specifico di questa strategia.

La classe client della strategia è [`WholePayloadSensitizerStrategy`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/CustomPayloadStrategy/CustomPayloadSensitizerStrategy.php) che dipende unicamente dal WholePayloadSensitizerStrategy. Un esempio di implementazione è presente nel [test](https://github.com/matiux/broadway-sensitive-serializer/blob/master/tests/Integration/SensitiveSerializer/Serializer/Strategy/CustomPayloadStrategy/CustomPayloadSensitizerStrategyTest.php#L188).

**Run Custom Strategy example**
[example/CustomStrategy](example/CustomStrategy)
```shell
./dc up -d
./dc enter
php example/CustomStrategy/example.php
```

# Riepilogo strategie
* Con la Whole Strategy puoi all'occorrenza decidere cosa **non** criptare, ma non per singolo evento; puoi escludere chiavi per tutti gli eventi soggetti a sensibilizzazione.
* Con la Partial Strategy definisci gli eventi che vuoi criptare, e per ogni evento definisci la lista di chiavi da escludere, tramite un semplice array.
* Con la Custom Strategy hai pieno controllo su come intervenire sul payload.

# Creazione automatica del modello [AggregateKey](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/DataManager/Domain/Aggregate/AggregateKey.php)

Il parametro [`PayloadSensitizer::$automaticAggregateKeyCreation`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PayloadSensitizer.php) determina se il modello `AggregateKey` deve essere creato automaticamente in fase di serializzazione, oppure se lo si vuole creare manualmente. Il controllo di esistenza del modello non viene effettuato nel metodo [`PayloadSensitizer::desensitize(array $serializedObject): array`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PayloadSensitizer.php#L106) in quanto sarebbe un controsenso; il processo di salvataggio degli eventi parte con il salvataggio e la relativa serializzazione di un primo evento, quindi quando si chiama il metodo `desensitize` si da per scontato che l'`AggregateKey` sia già stato creato. Diversamente verrà sollevata un'eccezione.

## Creazione automatica

In questa modalità il modello `AggregateKey`, se non esistente viene creato durante la chiamata al metodo [`PayloadSensitizer::sensitize(array $serializedObject): array`](https://github.com/matiux/broadway-sensitive-serializer/blob/master/src/SensitiveSerializer/Serializer/Strategy/PayloadSensitizer.php#L41). La chiave viene creata se non esiste, diversamente usa quella esistente:

```php
$decryptedAggregateKey = $this->automaticAggregateKeyCreation ?
   $this->createAggregateKeyIfDoesNotExist($aggregateId) :
   $this->obtainDecryptedAggregateKeyOrError($aggregateId);
```

## Creazione manuale

In questa modalità il modello `AggregateKey` deve esistere, se non c'è verrà sollevata un'eccezione. Questa modalità implica la creazione anticipata del modello. Il momento più conveniente potrebbe essere durante la creazione dell'Aggregato.

```php
$aggregateKeyManager->createAggregateKey($userId);

$user = User::create($userId, $name, $surname, $email, $registrationDate);

$users->add($user);
```

In linea generale il modo corretto per gestire la cosa in entrambe le modalità, sarebbe di eseguire il servizio di dominio in modo atomico, all'interno di una transazione. La libreria [ddd-starter-pack](https://github.com/matiux/ddd-starter-pack) fornire alcune astrazioni convenienti per gestire la cosa: [TransactionalApplicationServiceTest](https://github.com/matiux/ddd-starter-pack/blob/v3/tests/Integration/DDDStarterPack/Service/Application/TransactionalApplicationServiceTest.php)

# Diagramma architetturale
![Architecture diagram](https://raw.githubusercontent.com/matiux/broadway-sensitive-serializer/e0b35b968020f4eccc4c2975a4eafe36279cc024/doc/broadway-sensitive-serializer-architecture.svg)
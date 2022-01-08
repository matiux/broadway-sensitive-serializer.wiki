## Aggregato
Dato che questa wiki non vuole essere un manuale completo ai concetti in questione, ci limiteremo a chiamare il Modello, Aggregato e a ricordarci che l'Aggregato, in quanto tale, è la sorgente dei nostri eventi di dominio; un client chiederà all'aggregato `User` di creare un nuovo utente, richiesta che comporterà non solo la creazione dell'istanza, ma anche del relativo evento, `UserCreated`.

```php
class User extends EventSourcedAggregateRoot
{
    public static function crea(UserId $userId, string $name, string $surname, string $email, DateTimeImmutable $regDate): self
    {
        $user = new self();

        $user->apply(new UserCreated($userId, $name, $surname, $email, $regDate)));

        return $user;
    }
}

$user = User::create($userId, $name, $surname, $email, $registrationDate);

$users->add($user);
```


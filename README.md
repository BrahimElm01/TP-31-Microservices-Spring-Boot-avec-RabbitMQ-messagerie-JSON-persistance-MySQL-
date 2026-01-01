# TP 31 : Microservices Spring Boot avec RabbitMQ

Ce TP comprend deux mini-projets Spring Boot exploitant RabbitMQ pour l'échange de messages entre microservices.

## Structure des projets

### Mini-projet 1 : Messagerie JSON

#### 1. spring-rabbitmq-producer (port 8123)
- **Endpoint REST** : `POST http://localhost:8123/publish`
- **Exchange** : `2ite_micro_message_exchange` (TopicExchange)
- **Queue** : `2ite_micro_message_queue`
- **Routing Key** : `message_routingKey`

#### 2. spring-rabbitmq-consumer (port 8223)
- **Écoute** : `2ite_micro_message_queue`
- **Action** : Affiche les messages reçus dans la console

### Mini-projet 2 : Messagerie + MySQL

#### 1. microservices-messaging-producer (port 8081)
- **Endpoint REST** : `POST http://localhost:8081/api/produce`
- **Exchange** : `user.exchange` (DirectExchange)
- **Routing Key** : `user.routingkey`
- **Payload** : Objet `User` (userId, userName)

#### 2. microservices-messaging-consumer (port 8080)
- **Écoute** : `user.queue`
- **Action** : Persiste les objets `User` dans MySQL
- **Base de données** : `testdb` (table `user`)

## Pré-requis

1. **RabbitMQ** en cours d'exécution :
   ```bash
   docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
   ```
   - Port AMQP : 5672
   - Interface web : http://localhost:15672 (guest/guest)

2. **MySQL** (pour le mini-projet 2) :
   - Créer la base `testdb`
   - Utilisateur : `root` (mot de passe vide par défaut)

3. **JDK 17+**
4. **Maven**

## Configuration

### Mini-projet 1

**Producer** (`application.properties`) :
```properties
server.port=8123
spring.rabbitmq.addresses=localhost:5672
```

**Consumer** (`application.properties`) :
```properties
server.port=8223
spring.rabbitmq.addresses=localhost:5672
```

### Mini-projet 2

**Producer** (`application.yml`) :
```yaml
server:
  port: 8081
spring:
  rabbitmq:
    host: localhost
    username: guest
    password: guest
    port: 5672
    exchange: user.exchange
    routingkey: user.routingkey
```

**Consumer** (`application.yml`) :
```yaml
server:
  port: 8080
spring:
  rabbitmq:
    host: localhost
    username: guest
    password: guest
    port: 5672
    exchange: user.exchange
    queue: user.queue
    routingkey: user.routingkey
  datasource:
    url: jdbc:mysql://localhost:3306/testdb?useSSL=false&serverTimezone=UTC
    username: root
    password:
```

## Lancement

### Mini-projet 1

1. Lancer le Consumer :
   ```bash
   cd spring-rabbitmq-consumer
   mvn spring-boot:run
   ```

2. Lancer le Producer :
   ```bash
   cd spring-rabbitmq-producer
   mvn spring-boot:run
   ```

3. Tester avec Postman :
   - **POST** `http://localhost:8123/publish`
   - **Body** (JSON) :
     ```json
     {
       "message": "je suis oussama de 2ite"
     }
     ```

### Mini-projet 2

1. Démarrer MySQL et créer la base `testdb`

2. Lancer le Consumer :
   ```bash
   cd microservices-messaging-consumer
   mvn spring-boot:run
   ```

3. Lancer le Producer :
   ```bash
   cd microservices-messaging-producer
   mvn spring-boot:run
   ```

4. Tester avec Postman :
   - **POST** `http://localhost:8081/api/produce`
   - **Body** (JSON) :
     ```json
     {
       "userId": "1",
       "userName": "oussama"
     }
     ```

## Vérifications

### Mini-projet 1
- ✅ Messages affichés dans les logs du Consumer
- ✅ Exchange `2ite_micro_message_exchange` visible dans l'interface RabbitMQ
- ✅ Queue `2ite_micro_message_queue` visible

### Mini-projet 2
- ✅ Messages persistés dans la table `user` de MySQL
- ✅ Logs du Consumer affichent "persisted User(...)"
- ✅ Exchange `user.exchange` visible dans l'interface RabbitMQ
- ✅ Queue `user.queue` visible

## Note importante

Les fichiers `pom.xml` contiennent actuellement des balises `<n>` au lieu de `<name>`. Pour corriger cela, exécutez :

```powershell
Get-ChildItem -Path . -Recurse -Filter pom.xml | ForEach-Object {
    (Get-Content $_.FullName -Raw) -replace '<n>', '<name>' -replace '</n>', '</name>' | Set-Content $_.FullName
}
```

Ou modifiez manuellement chaque `pom.xml` en remplaçant `<n>` par `<name>`.


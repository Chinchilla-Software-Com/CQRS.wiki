## Diagram

![Architecture](https://raw.githubusercontent.com/cdmdotnet/CQRS/master/wiki/Onion%20Architecture.png)

Everything in this architecture builds in the layers from the inside out. Unlike most architectures where some form of technology, such as a SQL server is the core that ALL business decisions are made, in this architecture, the domain and business logic is central and all other decisions are based upon your domain and your business. *This is how it should have always been.*

### Layers

#### Domain Layer

The inner most layer, holding components 1 and 2 is the domain layer.

#### Infrastructure Layer

The second inner most layer, holding components 3, 4, 5 and 6 is the infrastructure layer.

#### Presentation Layer

The second outer most layer, holding components 7, 8, 9, 10 and 11 is the presentation layer.

#### API Layer

The outer most layer, holding component 12 is the API layer.

### Components

#### 1 Commands, Command Handlers and Aggregates

Here all business logic exists. These are considered private or internal visible within your business, or in a simple read/write model, these are the write operations.

#### 2 Events, Entities and Projections

Here all shared components exists. These are considered public or externally visible, or in a simple read/write model, these are the read operations.

#### 3 Event Bus

Distributes events (2) to event handlers (7) and projection builders (9)

#### 4 Event Store

Used to re-hydrate aggregates and the source of event reply for event handlers (7) and projection builders (9).

#### 5 Command Bus

Distributes commands (1) to command handlers (1)

#### 6 Data and Read Stores

#### 7 Event Handlers

#### 8 Repositories

Provides based CRUD operators for projections.

#### 9 Projection Builders

These are event handlers (7) solely focused on creating, updating and deleting projections (2).

#### 10 Query Strategies

An abstracted way to build domain projection, business logic based queries. Think LINQ.... but more business logic orientated and completed technology independent.

#### 11 Query Strategy Builders

Converts query strategies into projection queries

#### 12 API Services

The API services generally create commands (1) and send them to the command bus (5), as well as execute projection queries in repositories (8) by creating query strategies (10) and converting them into queries via query strategy builders (11).
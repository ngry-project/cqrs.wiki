This example demonstrates how to implement a complex save operation which includes 3 steps using CQRS.

Say, in order to perform save operation, we have to go through these steps:

1. create attachments from the data list;
2. save entity data (submit HTTP request with JSON payload);
3. associate created attachments with the entity.

## 1. Register the CQRS module in the root module of your app

This allows access to such global services as `EventBus`, `CommandBus`, `QueryBus`, and `ErrorBus`.

```ts
import { NgModule } from '@angular/core';
import { CqrsModule } from '@ngry/cqrs';

@NgModule({
  imports: [
    CqrsModule.forRoot(),
  ]
})
export class AppModule {
}
```

## 2. Implement the feature module

Typically, the feature module is the one lazy-loaded when the user navigates to a certain route.

### 2.1. Declare feature-specific commands

```ts
export class PrepareAttachmentsCommand {
  constructor(
    readonly entity: Entity,
    readonly items: Array<Item>,
  ) {
  }
}
```

```ts
export class SaveEntityCommand {
  constructor(
    readonly entity: Entity,
    readonly attachments: Array<Attachment>,
  ) {
  }
}
```

```ts
export class AddAttachmentsCommand {
  constructor(
    readonly entity: Entity,
    readonly attachments: Array<Attachment>,
  ) {
  }
}
```

### 2.2. Declare feature-specific events

```ts
export class FormSubmitEvent {
  constructor(
    readonly entity: Entity,
    readonly attachments: Array<Attachment>,
  ) {
  }
}
```

```ts
export class PrepareAttachmentsDoneEvent {
  constructor(
    readonly entity: Entity,
    readonly attachments: Array<Attachment>,
  ) {
  }
}
```

```ts
export class SaveEntityDoneEvent {
  constructor(
    readonly entity: Entity,
    readonly attachments: Array<Attachment>,
  ) {
  }
}
```

```ts
export class SaveAttachmentsDoneEvent {
  constructor(
    readonly entity: Entity,
    readonly attachments: Array<Attachment>,
  ) {
  }
}
```

### 2.3. Register feature-specific command, event, query, error handlers and sagas in feature module

```ts
import { NgModule } from '@angular/core';
import { CqrsModule } from '@ngry/cqrs';

@NgModule({
  imports: [
    CqrsModule.forFeature({
      commands: [
        PrepareAttachmentsHandler,
        SaveEntityHandler,
        SaveAttachmentsHandler,
      ],
      events: [
        SavedHandler,
      ],
      sagas: [
        SaveSaga,
      ],
    }),
  ],
})
export class FeatureModule {
}
```

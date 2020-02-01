# UI Telemetry

- [Getting Started](getting-started)
  - [Install](getting-started-install)
  - [Initialize](getting-started-initialize)
- [Glossary](glossary)
- [API](api)
  - [Init](api-init)
  - [Strategies](api-strategies)
    - [Attribute](api-strategies-attribute)
    - [Label](api-strategies-label)
  - [Event Map](api-event-map)

## TODO

- [ ] include metadata in event

## Glossary

TODO: move to _after_ "Getting Started"

### User Interaction

An action the user has performed -- `click`, `focus`, `change`, etc. -- by interacting with the UI.

### Interaction Event

An object manifesting from a _user interaction_.

```ts
enum InteractionType {
  Click,
  Focus,
  Blur,
  Change,
  Input,
  // TODO
}

interface InteractionEvent {
  type: InteractionType;
  path: string[];
}
```

### Path

A collection that represent which elements were interacted with from an <dfn>event</dfn>.

### Event Map

A dictionary of statically defined events (that would be useful to log/track) and interaction event [path] matchers.

Used to map raw event data to statically defined events.

## Getting Started

### Install

```sh
npm install ui-telemetry
```

Or from a CDN:

```html
<script src="TODO" />
```

### Initialize

Choose a _stratgey_ and _event map_; more on strategies [here](TODO) and event maps [here](TODO).

```ts
import * as uiTelemetry from 'ui-telemetry';

const telemetry = uiTelemetry.init({
  eventMap: [
    ['Create note', [/list/, 'create']],
    ['Delete note', [/list/, 'delete'],
  ],
  strategy: uiTelemetry.strategies.label(),
});

telemetry.subscribe(event => {
  analytics.log(event);
});
```

TODO: or

```ts
import { init, strategies } from 'ui-telemetry';

const telemetry = init({
  eventMap: [
    ['Create note', [/list/, 'create']],
    ['Delete note', [/list/, 'delete'],
  ],
  strategy: strategies.label(),
});

telemetry.subscribe(event => {
  analytics.log(event);
});
```

## API

### Init

```ts
interface UiTelemetry {
  init(config: InitConfig): Observable<InteractionEvent>;
  strategies: { [name: string]: Strategy };
}

interface InitConfig {
  strategy: Strategy;
  map: TODO;
}
```

### Strategies

A <dfn>strategy</dfn> defines how a <dfn>path</dfn> is created from an <dfn>event</dfn>.

#### Label

Generates a _path_ based on the _computed label_ of each traversed element.

TODO: define "computed label"

```ts
function label(config?: LabelConfig): Strategy;

interface LabelConfig {
  formatTag?(tag: string): void;
}
```

##### Config

###### `formatTag`

Default: TODO

Function used to format each _tag_ while creating a _path_. Use this option to change the casing, remove/replace whitespace, etc.

```ts
{
  formatTag: pipe(toLower, trim, spacesToDash),
}

// "Hello World" ➔ "hello-world"
```

##### Examples

```html
<body>
  <h1>Some List</h1>
  <section>
    <h1>Actions</h1>
    <button>Create</button>
  </section>
</body>
```

If a user clicks on the `button`, the following _path_ will be created.

```json
["some-list", "actions", "create"]
```

> 🗣️ The _config properties_ `transformPath` and `preservePathCase` can be used to customize the generated _path_.

###### ARIA

This strategy will still work with _computed labels_.

```html
<table aria-label="Movies">
  <tr>
    <th id="selection-heading">Select</th>
  </tr>
  <tr>
    <td>
      <input
        aria-labelledby="selection-heading" 
        type="checkbox"
      />
    </td>
  </tr>
</table>
```

Generating the following _path_ if the checkbox were interacted with:

```json
["movies", "select"]
```

#### Attribute

Generates a _path_ based on an attribute set on the traversed elements.

```ts
function attribute(config?: AttributeConfig): void;

interface AttributeConfig {
  attributeName?: string;
}
```

##### Config

###### `attributeName`

Default: `'data-tag'`

Specifies the attribute that hosts the tag(s) on each element when generating a _path_.

##### Examples

```html
<body>
  <div data-tag="some-list">
    <section data-tag="actions">
      <button data-tag="create">Create</button>
    </section>
  </div>
</body>
```

If a user clicks on the `button`, the following _path_ will be created.

```json
["some-list", "actions", "create"]
```

### Event Map

TODO

---

```ts
uiTelemetry.init(...)
  .pipe(observeOn(idleSchedular(2000)))
  .subscribe(event => {
    analyticsWorker.postMessage(event);
  });
```



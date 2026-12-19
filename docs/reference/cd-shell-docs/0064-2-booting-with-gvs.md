The new tests establish an important step forward for GVS: event expressions can pass more than literal strings. They can also pass controller properties, object values, arrays, and nested structures, while `tokenizeTopLevel()` separates arguments without splitting commas inside those structures.

I would document this as a current GVS capability, while distinguishing what the supplied implementation demonstrates from capabilities planned for later. The documentation should also explain the execution pipeline, the responsibilities of the participating classes and methods, and the `(click)` syntax in its own section.

One implementation detail deserves an explicit note: `parseArguments()` uses `new Function()` to evaluate object and array literals. That has security implications when templates or event expressions are not fully trusted. The developer documentation should describe the current behavior accurately and flag this as a hardening opportunity rather than implying that arbitrary expressions are safely sandboxed.

# GVS Developer Guide: Template Composition and Event Binding

**Project:** CorpDesk / cd-node\
**Subsystem:** GVS (GUI/View System)\
**Status:** Current implementation and verified development behavior\
**Scope:** GVS discovery and pipeline integration, controller event binding, argument parsing, and the current `(click)` implementation.

---

## 1. Introduction

GVS provides a mechanism for discovering directive-bearing elements in a rendered template, organizing those elements into a hierarchical discovery tree, and dispatching them through a directive-processing pipeline.

The current implementation supports event expressions written directly in HTML templates. These expressions identify a controller method and optionally supply arguments to it.

For example:

```
<button
  (click)="testButton()"
  type="button"
  class="btn btn-primary">
  Test
</button>
```

The GVS event-binding mechanism discovers the `(click)` attribute, resolves its expression, finds the corresponding controller method, parses its arguments, and registers a DOM event listener.

The implementation has also been extended to support:

- Method calls without arguments.
- String, numeric, Boolean, `null`, and `undefined`-style argument literals, with the current implementation mapping both `null` and `undefined` to JavaScript `null`.
- Controller properties as arguments.
- Nested controller property paths.
- Object and array argument expressions.
- Commas within strings, objects, arrays, and nested expressions.
- The `$event` placeholder, which the listener resolves to the actual DOM event.

The current event-binding implementation is demonstrated with `(click)`. Support for other standard DOM events is a planned extension and should not be considered verified by this guide.

## 2. Architectural overview

GVS separates discovery, processing, and event execution into cooperating services.

### 2.1 Main responsibilities

| Class or component            | Responsibility                                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------------------- |
| `GvsService`                  | Coordinates GVS compilation and the structural processing pass.                                       |
| `GvsNodeTreeService`          | Discovers directive-bearing elements and constructs the hierarchical discovery tree.                  |
| `GvsPipelineService`          | Processes discovered nodes and dispatches event directives through the directive registry.            |
| `GvsDirectiveRegistryService` | Resolves a discovered directive definition to its registered implementation.                          |
| `GvsOnDirectiveService`       | Compiles event expressions, resolves controller methods and arguments, and registers event listeners. |
| `GvsDomBindingController`     | Exposes DOM-binding facilities, including the optional `binder.registerDomListener()` mechanism.      |
| GVS reconciliation registry   | Coordinates conditional runtime reconciliation after compilation.                                     |

These responsibilities are intentionally separate. Discovery does not need to execute the controller method, and the pipeline does not need to understand the syntax of every event expression.

### 2.2 The design principle

The template expresses the developer's intent:

```
<button (click)="auth(user, credentials)">Login</button>
```

The discovery mechanism identifies the element as an event-directive host. The pipeline dispatches the event directive. The directive interprets the expression and connects the DOM event to the controller.

This separation makes it possible to expand event binding without embedding event-expression parsing in the node-tree builder or the general pipeline.

## 3. Event binding: the `(click)` implementation

### 3.1 Basic controller method invocation

A controller can expose a method for a template event:

```
export const ctlSignInSoc = {
  async testButton() {
    alert("GVS click handler invoked");
  },
};
```

The template invokes the method through:

```
<button (click)="testButton()" type="button">
  Test
</button>
```

The expression has two parts:

- `(click)` identifies the DOM event.
- `testButton()` identifies the controller method to invoke.

The method is invoked with the controller as its `this` context.

### 3.2 Passing literal arguments

Event expressions can supply arguments directly.

```
<button
  (click)="auth('john-doe', 'demo-password')"
  type="button">
  Login
</button>
```

The implementation recognizes quoted string arguments and removes their surrounding quotes.

Other currently handled literal forms include:

```
<button (click)="inspect(42, true, false, null)" type="button">
  Inspect
</button>
```

The current parser also maps the literal `undefined` to `null`. It therefore does not preserve the distinction between these two values when supplied as argument expressions.

**HTML quoting convention:** Use a double-quoted HTML attribute and single quotes for strings inside the expression. Nested, unescaped double quotes can prematurely terminate an HTML attribute.

### 3.3 Passing controller properties

The controller can hold state that the template passes to an event handler.

```
export const ctlSignInSoc = {
  user: "john-doe",

  credentials: {
    password: "123456",
    consumerGuid: "123456",
  },

  async auth(user: string, credentials: any) {
    console.log("auth() called with:", {
      user,
      credentials,
    });
  },
};
```

The template becomes:

```
<button
  (click)="auth(user, credentials)"
  type="button"
  class="btn btn-primary">
  Login
</button>
```

When the expression is compiled, `parseArguments()` resolves `user` and `credentials` against the controller.

The supplied test log confirms that the parsed arguments contain:

```
[
  "john-doe",
  {
    password: "123456",
    consumerGuid: "123456",
  },
]
```

This demonstrates that object-valued controller state can be passed as a method argument without converting the object to a string.

### 3.4 Passing object and array literals

The argument parser also recognizes expressions beginning and ending with object or array delimiters.

For example:

```
<button
  (click)="auth('john-doe', { password: '123456', consumerGuid: '123456' })"
  type="button">
  Login
</button>
```

An array can similarly be supplied as an argument:

```
<button
  (click)="inspect(['alpha', 'beta', 'gamma'])"
  type="button">
  Inspect
</button>
```

The parser uses `tokenizeTopLevel()` to separate method arguments without splitting commas that occur inside nested objects, arrays, parentheses, or quoted strings.

The current implementation evaluates object and array expressions using `new Function()`. This is a current implementation detail, not a guarantee that arbitrary expressions are safely sandboxed. See the security section below.

### 3.5 Passing `$event`

The argument parser recognizes `$event` as a special placeholder:

```
<button
  (click)="handleClick($event)"
  type="button">
  Click me
</button>
```

`parseArguments()` returns the placeholder as the string `"$event"`. When the DOM listener executes, it replaces that placeholder with the actual event object before calling the controller method.

A controller can therefore inspect the event:

```
export const exampleController = {
  handleClick(event: Event) {
    console.log("Event type:", event.type);
    console.log("Target:", event.target);
  },
};
```

This behavior is implemented in the listener's argument-resolution step, rather than by treating `$event` as an ordinary controller property.

## 4. How the mechanism works

### 4.1 Compilation after template rendering

In the template-GVS boot path, the template is rendered before the event-binding compilation step runs.

The application supplies the rendered root, controller, and client context to the GVS compilation process. The logs identify the root as `div#app` and the active controller as `sign-in-soc`.

This order matters: compiling before the template exists would leave the directive unable to find the relevant DOM element.

### 4.2 Discovery and hierarchical tree construction

`GvsNodeTreeService.build()` inspects the rendered DOM using the registered GVS selectors and event-attribute discovery rules.

For the example button, the logs show the discovered directive:

```
[GVS][Scanner] Hierarchical Discovery Tree
├── [gvsOn] default
```

The original template uses `(click)`, while the discovery tree represents the event host as `gvsOn`.

This is a distinction between template syntax and the internal directive identity. The event attribute expresses the event to handle; `gvsOn` identifies the directive responsible for handling it.

### 4.3 Pipeline dispatch

`GvsPipelineService.run()` traverses the discovered nodes. The event-directive processing branch recognizes event directives and resolves their implementation through `GvsDirectiveRegistryService`.

The event directive is compiled once per directive name during a pipeline invocation. Event nodes are then marked processed and excluded from the ordinary factory-processing path.

This allows event binding to participate in the existing GVS pipeline without being treated as a conditional-element factory.

The current implementation also contains a temporary name-based fallback for `gvson`. The longer-term direction is to rely on the directive's registered event kind consistently.

### 4.4 Expression parsing and listener registration

`GvsOnDirectiveService.compile()` currently scans the root for `(click)` attributes.

For each matching element, it:

1. Reads the expression.
2. Checks the element's `__gvs_click_bound` marker.
3. Calls `parseInvocation()` to resolve the method and arguments.
4. Creates a DOM listener.
5. Resolves `$event` placeholders when the listener runs.
6. Invokes the method using `method.apply(controller, resolvedArgs)`.
7. Registers the listener with the binder when `registerDomListener()` is available.

The element marker is used to avoid rebinding an unchanged expression. Its current limitations are discussed in Section 7.

### 4.5 Reconciliation

After the structural pass completes, the GVS lifecycle attempts reconciliation.

The observed logs report zero conditional runtimes and no conditional reconciliation work. This is consistent with a template that contains an event-bound button but no active conditional runtimes.

Event binding and conditional reconciliation are related through the overall GVS lifecycle, but they are separate responsibilities.

## 5. Class and method reference

### `GvsService`

**`compile()`**

Coordinates the compilation strategy and structural pass. The observed implementation selects the `inline-js` strategy, builds the discovery tree, runs the pipeline, and completes the structural pass before reconciliation.

### `GvsNodeTreeService`

**`build()`**

Builds the hierarchical discovery tree from the rendered DOM.

Its observed responsibilities include:

- Starting from the supplied root.
- Applying the configured directive selectors and event-discovery rules.
- Identifying directive-bearing elements.
- Producing the tree consumed by the pipeline.

### `GvsPipelineService`

**`run()`**

Traverses discovered nodes and dispatches event directives. It resolves the directive implementation through the registry and marks the event node as processed rather than sending it through the normal factory-based processing path.

### `GvsDirectiveRegistryService`

**`resolve(node.def)`**

Resolves a discovered directive definition to its implementation. For an event node, this provides the `GvsOnDirectiveService` instance that performs event compilation.

### `GvsOnDirectiveService`

**`compile(ctx)`**

The entry point for event binding. It obtains the root and controller from the runtime context, discovers event-bearing elements, and arranges their listeners.

**`parseInvocation(expr, controller)`**

Parses the method invocation expression. The current method-name pattern is:

```
/^([a-zA-Z_$][\w$]*)\s*\((.*)\)$/
```

It resolves the method on the controller, calls `parseArguments()` for the argument expression, and returns the method and arguments.

This pattern supports a method name followed by parentheses. It is not a complete JavaScript expression parser.

**`parseArguments(argsExpr, controller)`**

Resolves each argument token. Its current branches recognize the `$event` placeholder, null-like literals, quoted strings, Boolean literals, numbers, object/array expressions, and controller property paths.

A property path such as `user.profile.id` is resolved by walking the controller object one property at a time.

**`tokenizeTopLevel(argsExpr)`**

Splits the argument expression at commas that are outside quoted strings and nested braces, brackets, and parentheses. It tracks nesting depth and basic string escaping so that commas inside nested structures are preserved.

### `GvsDomBindingController`

The event directive accesses the optional `binder.registerDomListener()` facility through the controller binding interface. The exact lifecycle and disposal guarantees depend on the binder implementation and should be verified separately before being documented as guaranteed behavior.

## 6. Sequence diagram

The following diagram summarizes the verified compilation path and the later runtime event invocation.

```mermaid
sequenceDiagram
    participant M as MenuService / Template Lifecycle
    participant GS as GvsService
    participant NT as GvsNodeTreeService
    participant P as GvsPipelineService
    participant R as GvsDirectiveRegistryService
    participant ON as GvsOnDirectiveService
    participant B as DOM Binder
    participant DOM as Browser DOM
    participant C as Controller

    M->>GS: Compile after template rendering
    GS->>NT: build(root)
    NT->>NT: Discover event attributes
    NT-->>GS: Hierarchical discovery tree
    GS->>P: run(tree, context)
    P->>R: resolve(event directive)
    R-->>P: GvsOnDirectiveService
    P->>ON: compile(context)
    ON->>DOM: Find (click) elements
    ON->>ON: parseInvocation(expression, controller)
    ON->>ON: parseArguments(argument expression)
    ON->>DOM: addEventListener("click", listener)
    opt Binder registration available
        ON->>B: registerDomListener(element, "click", listener)
    end
    ON-->>P: Event directive compilation completes
    P-->>GS: Pipeline completes
    GS->>GS: Reconcile conditional runtimes

    Note over DOM,C: Later, when the user clicks
    DOM->>ON: Invoke registered listener(event)
    ON->>ON: Resolve $event placeholders
    ON->>C: method.apply(controller, resolvedArgs)
    C-->>DOM: Controller method effects
```

The diagram shows the observed architecture, not a guarantee that every error path, listener-disposal path, or conditional DOM replacement scenario has been tested.

## 7. Current limitations and implementation considerations

The following points should be kept in view as GVS develops.

### 7.1 Event coverage

The current `GvsOnDirectiveService.compile()` implementation scans specifically for `(click)` attributes and attaches a `"click"` listener.

The broader architecture is intended to support a shared event directive, but `input`, `change`, `submit`, keyboard events, and other DOM events must not yet be advertised as verified by this implementation record.

### 7.2 Expression grammar

`parseInvocation()` uses a regular expression rather than a full expression parser. The current supported form is a controller method invocation with a parenthesized argument list.

Complex JavaScript expressions, chained method calls, optional calls, arrow functions, and arbitrary template-language expressions are not established as supported.

`tokenizeTopLevel()` handles delimiter nesting and basic quoted-string boundaries. It should not be treated as a complete JavaScript lexer.

### 7.3 Evaluation and trust boundaries

The object/array branch uses:

```
new Function(`return (${arg});`)();
```

This executes JavaScript source. Consequently, it is not limited to constructing passive data literals: a sufficiently expressive input may execute code.

**Security recommendation:** Do not treat template expressions as trusted merely because they appear in HTML. Before allowing untrusted templates or expressions, replace this evaluation mechanism with a constrained parser or another approach that constructs permitted data values without executing arbitrary source. The same trust-boundary review should cover how templates enter the application and how controller methods are exposed.

### 7.4 Listener lifecycle and repeated compilation

The current `__gvs_click_bound` marker avoids rebinding when an element has already been bound to the same expression.

Further lifecycle checks are needed to establish:

- Whether changing the expression removes the previous listener.
- Whether repeated compilation is idempotent across all lifecycle paths.
- Whether binder registration duplicates listener ownership or supports deterministic cleanup.
- What happens when the controller or DOM element is destroyed or replaced.

The marker alone does not establish cleanup behavior.

### 7.5 Form submission

A button inside a form may use `type="submit"`. If its click handler performs an operation and the form's submit handler also performs an operation, the browser's default submission behavior may result in two execution paths.

Use `type="button"` for actions that should not submit the form. Where submission is intended, define and test the interaction between click handling, form submission, validation, and default browser behavior. Do not assume that event binding automatically prevents default actions.

### 7.6 Error handling

The current argument parser catches errors while resolving individual tokens, logs the error, and returns `undefined` for that argument. That behavior should be understood when designing controller methods: a failed argument resolution does not necessarily prevent the method from being invoked.

A future hardening step should define a consistent policy for malformed expressions, unknown methods, failed argument evaluation, and controller exceptions.

## 8. Projected capabilities

These are proposed development directions, not claims about the current implementation.

1. **General event binding:** Extend the shared directive to discover and bind multiple standard DOM events, preserving the event name rather than hard-coding `"click"`.
2. **Consistent event metadata:** Use `GvsDirectiveKind.EVENT` and registered directive metadata as the authoritative event-directive identity, removing the temporary name-based fallback.
3. **Reliable listener lifecycle:** Track listener registrations consistently, replace stale bindings when expressions change, and dispose listeners when their elements or runtime contexts are destroyed.
4. **Safer argument parsing:** Replace dynamic code evaluation with a constrained expression parser and explicitly document the supported argument grammar.
5. **Stronger diagnostics:** Provide structured diagnostics for discovery, directive resolution, expression parsing, method resolution, listener registration, and runtime invocation.
6. **Automated regression coverage:** Add tests for multiple elements, repeated compilation, controller property paths, nested objects and arrays, `$event`, invalid expressions, unknown methods, and listener cleanup.
7. **Template composition:** Continue developing reusable named components composed from controller/template units. Event binding should remain one of the foundational mechanisms that makes composed templates interactive.
8. **Developer tooling:** Consider validating event expressions during compilation and reporting actionable errors before the user interacts with the page.

## 9. Developer usage summary

For the current implementation, developers can use `(click)` to invoke a controller method with supported arguments.

```
export const exampleController = {
  user: "john-doe",

  credentials: {
    password: "123456",
    consumerGuid: "123456",
  },

  async auth(user: string, credentials: any) {
    console.log({ user, credentials });
  },

  handleClick(event: Event) {
    console.log(event.type);
  },
};
```

```
<button
  (click)="auth(user, credentials)"
  type="button">
  Login
</button>

<button
  (click)="handleClick($event)"
  type="button">
  Inspect event
</button>
```

The developer should ensure that the method exists on the controller, arguments resolve as intended, and the button's native browser behavior is appropriate for the action.

## 10. Implementation record and verification status

The recorded development tests establish the following behavior:

- A rendered template's `(click)` attribute is discovered as a `gvsOn` event-directive node.
- The GVS pipeline dispatches the event directive through the registry.
- The event directive resolves a controller method and parses its arguments.
- Controller properties, including an object-valued property, can be passed to the method.
- The click listener invokes the intended controller method in the tested scenario.
- The structural pass completes and reconciliation runs afterward.

These results establish a useful working foundation for GVS event binding. They do not, by themselves, establish support for every DOM event, complete JavaScript expression syntax, safe evaluation of untrusted templates, or guaranteed listener cleanup.

**Recommended baseline:** Preserve this working implementation, record the current `(click)` behavior as the first supported event-binding case, and use the projected capabilities as the roadmap for subsequent experiments and documentation updates.

The documentation is now structured around the implementation you have demonstrated: current capabilities first, the internal mechanism and sequence diagram next, and limitations and future extensions clearly separated. This should serve as a practical baseline for the developer guide without prematurely claiming that the other event types have been implemented.
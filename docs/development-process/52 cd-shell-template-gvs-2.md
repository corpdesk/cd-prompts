# Prompt:

Note that the aim is to make the resulting page exactly as shown in the template text represented by APP_LOGIN_SOC.
But GVS should allow us to have working buttons and ability to program the elements in the page.

# Response:

That clarification is important because it establishes the visual fidelity requirement for GVS. We are not trying to redesign `APP_LOGIN_SOC` or replace its HTML with a new GVS-generated layout. We want to preserve the existing template's output while progressively adding programming capabilities.

## 1. The governing principle

GVS should enhance the template, not change its intended appearance.

The existing `APP_LOGIN_SOC` template remains the visual specification. When rendered through GVS, the resulting page should look exactly as it does when rendered through the current template mechanism.

`APP_LOGIN_SOC`

Existing HTML structure, classes, styling, assets and content

GVS processing

Interpret directives, connect data and register behavior

Rendered login page

Same intended appearance, now with programmable elements

The key distinction is that GVS adds behavior and dynamic capabilities without imposing a new visual design.

## 2. What should remain unchanged?

For `APP_LOGIN_SOC`, GVS must preserve:

* The existing HTML elements and their intended hierarchy.

* CSS classes, IDs, attributes and styling hooks.

* Images, icons, background visuals and other referenced assets.

* Text, labels, form fields, buttons and their initial arrangement.

* The existing template and asset-loading process.

We should not require `ui-theme-loader`, new theme configuration, or an alternative asset pipeline to achieve this first milestone.

There is one important technical qualification: the final DOM may contain additional nodes or updated attributes when GVS directives are used. The requirement is identical intended presentation and unchanged behavior for ordinary static markup, not necessarily byte-for-byte identical DOM serialization.

## 3. What GVS should add

The first capability is to make existing elements programmable without requiring the developer to reconstruct them.

For example, imagine that `APP_LOGIN_SOC` already contains a login button. Its appearance should stay as defined by the template, while GVS provides a way to attach an action.

Conceptually, the template could evolve towards this pattern:

HTML

```
<button
  type="button"
  (click)="loginController.signIn()">
  Sign in
</button>
```

This is illustrative syntax, not a claim that the current GVS implementation already supports this exact expression format.

The resulting capability should include:

1. Event handling: buttons can invoke controller methods.

2. Data binding: displayed values can come from application or controller state.

3. Conditional rendering: elements can appear or disappear according to state.

4. Repeated elements: lists can be rendered from collections.

5. Form handling: fields can be read, validated and submitted.

6. Lifecycle management: event listeners and other resources can be cleaned up when a view is deactivated.

These features should be introduced incrementally. A static login page should not need to adopt every GVS directive before it can render correctly.

## 4. The most important implementation decision

I recommend that we separate template preservation from template programming.

| Concern                               | Responsibility                                                   |
| ------------------------------------- | ---------------------------------------------------------------- |
| `APP_LOGIN_SOC`                       | Defines the initial visual structure                             |
| Existing template and asset mechanism | Supplies the HTML, CSS, images and scripts                       |
| GVS compiler                          | Processes supported directives and bindings                      |
| GVS runtime/binder                    | Connects elements to controller state and events                 |
| Application controller                | Implements actions such as sign-in and validation                |
| `app.ts`                              | Coordinates bootstrap and selects the appropriate rendering path |

This separation means that we can first pass the existing login template through GVS with no meaningful visual transformation. We can then introduce bindings and event handling one feature at a time.

It also gives us a useful regression test: the static template path and the GVS path should render equivalently when no GVS features are used.

## 5. Progressive implementation plan

1. Preserve and baseline the existing page. Capture the current `APP_LOGIN_SOC` rendering, including its styling, assets and interactive elements. Confirm the baseline works before introducing GVS.

2. Introduce an opt-in GVS rendering path. Let `app.ts` select GVS for one formation while keeping the existing static path as the fallback. Do not introduce theme-loader dependencies.

3. Prove visual equivalence. Render the unmodified template through GVS and compare it with the static version. Resolve any lost scripts, changed classes, missing images or altered layout.

4. Make one existing button programmable. Bind an action to a controller method and demonstrate that the button still looks and behaves as intended.

5. Add state and structural directives. Progress to interpolation, conditional rendering and loops, preserving the original appearance when the associated features are inactive.

6. Establish the Angular-like development pattern. Introduce clear controller/view responsibilities, forms, lifecycle hooks, navigation and reusable components as the implementation matures.

## 6. The acceptance test for our first milestone

The first milestone should be considered successful when:

* `app.ts` boots the page through the new GVS path.

* The rendered login page matches the existing `APP_LOGIN_SOC` presentation.

* Existing assets and styling continue to work.

* A button invokes a controller action.

* The static rendering path remains available as a fallback.

* No `ui-theme-loader` or unrelated asset-system changes are required.

One additional caution: we should not confuse making a button clickable with implementing authentication. Initially, a button can invoke a test controller method and demonstrate the binding mechanism. Actual sign-in, validation, session handling and navigation can then be integrated through their proper application services.

The architectural goal is therefore to preserve the template as the visual source of truth while making GVS the progressive programming layer around it. That gives us a low-risk route from the current `cd-shell` implementation towards Angular-like development—and eventually a Shirixa application—without first rebuilding the interface.



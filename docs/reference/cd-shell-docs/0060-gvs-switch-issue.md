

---

### **Forensic Engineering Report: GVS Structural Directive Failure Analysis**

#### **1. Introduction: The GVS Design**

The **Gemini View System (GVS)** is a structural directive engine designed for declarative logic in vanilla JS. It follows a three-phase model:

* **Phase 1 (Scanning):** Locates `*gvs` attributes in the template.
* **Phase 2 (Materialization):** Replaces logical nodes with **Comment Anchors** and stores original nodes in a **Scoped Registry**.
* **Phase 3 (Reconciliation):** Mounts/Unmounts nodes next to anchors based on Controller state.

#### **2. The Intention**

In the `gvs-doc-switch.controller.js` demo:

* **Initial State:** `status: "idle"`.
* **Expected Behavior:** GVS should instantly mount the "System is idle" alert while keeping other branches in memory.
* **Interaction:** User clicks (e.g., "Success") should trigger a swap of the alert boxes.

#### **3. Planned Sequence Diagram (The Temporal Collision)**

The diagram below shows how the **UI System's stabilization** effectively destroys the work GVS performs during Phase 2.

```mermaid
sequenceDiagram
    participant MS as MenuService
    participant GVS as GVS Engine
    participant UI as UI System (Bootstrap Adapter)
    participant DOM as Live Document

    MS->>DOM: Inject innerHTML (Raw Template)
    Note over DOM: Template contains *gvs attributes

    rect rgb(240, 240, 240)
    Note right of GVS: Phase 2: Materialization
    MS->>GVS: compile(root)
    GVS->>DOM: Create Comment Anchors
    GVS->>GVS: Store original nodes in Registry
    end

    rect rgb(255, 230, 230)
    Note right of UI: The Destructive Phase
    MS->>UI: onDomStable() / bindToDom()
    UI->>DOM: Clone/Re-render container for Styles
    Note over DOM: Original GVS Anchors are now "Disconnected"
    end

    rect rgb(230, 240, 255)
    Note right of GVS: Phase 3: Reconciliation
    GVS->>DOM: mount("idle" node)
    Note over DOM: FAILURE: Mounting to Disconnected Anchor
    end

    MS->>MS: Set Active Controller

```

#### **4. Observed Behavior vs. Expected**

| Feature | Expected Result | Observed Result |
| --- | --- | --- |
| **GVS Compilation** | Nodes replaced by anchors; Registry populated. | **Success** |
| **Initial Mount** | "Idle" alert is inserted into the document. | **Failure** |
| **UI Visibility** | User sees the "Idle" status alert on screen. | **Invisible** |
| **State Connection** | `parentIsConnected` property should be `true`. | **False (Disconnected)** |

#### **5. Detailed Problem Statement**

The logs confirm that GVS executes exactly as designed, but its **anchors are becoming "Ghosts."**

1. **Phase 2** creates valid anchors in the DOM.
2. The **UI System (Bootstrap538Adapter)** then stabilizes the page, which involves re-evaluating the DOM tree.
3. During this stabilization, the browser discards the specific node instances GVS used for anchoring.
4. **Phase 3** attempts to mount content to those discarded nodes.

#### **6. Summary of Unsuccessful Intervention Attempts**

* **Post-Quiescence:** Running GVS only after the `DomStabilityProbeService` reported "Quiet." (Failed: The UI Binder still ran one final destructive pass *after* the probe).
* **Double-Tick Sync:** Using `requestAnimationFrame` + `setTimeout`. (Failed: Even after a paint cycle, the anchors were not found in the live tree).
* **Late-Binding:** Re-acquiring the root via `getElementById` at the moment of mount. (Failed: The internal anchors *within* the root were already orphans).

---

**Consultation Goal:**
We need to determine a **Lifecycle Handshake**. How can the GVS Engine wait until the **CdDirectiveBinderService** has finished its "destructive" stabilization, or how can the Binder be instructed to "persist" GVS comment anchors during its re-rendering phase?

Would you like me to provide this report in a markdown file format or a specific document layout?
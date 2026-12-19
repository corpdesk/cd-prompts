# Processing request to modify user profile.

This guide outlines the standardized pattern for managing and modifying JSON-based profile fields within the **Corpdesk API**. It is based on the implementation of the `userProfile` in the `UserModel` and serves as the blueprint for upcoming entities like `consumerProfile`.

---

# Developer Guide: JSON Profile Update Pattern

In Corpdesk, complex metadata (like permissions, preferences, and social links) is often stored in a single JSON column (e.g., `user_profile`) rather than individual database columns. This allows for a flexible, schema-less extension of entities.

## 1. The Architectural Flow

The pattern follows a strict five-step sequence to ensure data integrity and security:

1. **Request (JSON Payload):** The client sends a `jsonUpdate` array specifying the "path" to the data and the new "value".
2. **Controller:** A standard action method receives the request and passes it to the corresponding service.
3. **Service (Orchestration):** The service fetches the existing JSON, validates it, and coordinates the merge.
4. **ProfileServiceHelper (Logic):** A utility class that uses `JMorph` to safely apply updates to the JSON structure without destroying existing data.
5. **Persistence:** The service saves the stringified JSON back to the database.

---

## 2. Implementation Components

### A. The Request Payload (`ICdRequest`)

Clients must use the `f_vals[0].jsonUpdate` structure. This avoids sending the entire profile back and forth, reducing bandwidth and merge conflicts.

- **`path`**: An array representing the key hierarchy (e.g., `["fieldPermissions", "userPermissions"]`).
- **`value`**: The new data to be placed at that path.

### B. The Service Layer (`UserService`)

The service method (e.g., `updateUserProfile`) handles the heavy lifting:

- **Session Context:** It retrieves `sessionDataExt` to identify the current user and their permissions.
- **Existing Data Fetch:** It calls `existingUserProfile()` (using `this.b.read`) to get the current state from the DB.
- **Validation:** The `validateProfileData()` method checks for required fields or size limits (e.g., bio length).
- **Merging:** It calls `this.modifyProfile()`, which wraps the `ProfileServiceHelper`.

### C. The Helper (`ProfileServiceHelper`)

This class is the "brain" of the JSON transformation. It supports two types of updates:

1. **Default Morphing:** Uses `JMorph.applyUpdates` to update standard key-value pairs based on the provided path.
2. **Context-Aware Handlers:** Developers can register specific handlers (`IProfileMutationHandler`) for complex logic, such as modifying nested ACL roles or entity memberships.

---

## 3. Standard Patterns for New Entities (e.g., `consumerProfile`)

When you develop the **`consumerProfile`**, follow these naming and structural conventions derived from the `userProfile` pattern:

1. **Model Definition:** Add a `consumerProfile` column of type `string` (or `json` depending on the DB) to your `ConsumerModel`.
2. **Interface Definition:** Create an `IConsumerProfile` interface that extends base attributes like `fieldPermissions` and `userData`.
3. **Default Config:** Define a `consumerProfileDefault` constant to initialize new consumers with a valid, secure JSON structure.
4. **Service Methods:**

- `existingConsumerProfile(req, res, id)`: To fetch the current JSON.
- `updateConsumerProfile(req, res)`: To orchestrate the update.
- `validateConsumerProfile(req, res, data)`: To enforce business rules.

## 4. Security Considerations

- **Sanitization:** Always use `ProfileServiceHelper.sanitizeProfile()` to remove sensitive fields (like passwords or hashes) before returning the updated profile to the client.
- **Field Permissions:** The `fieldPermissions` object within the JSON should be used to determine if the requesting actor has `read`, `write`, or `execute` access to specific sub-fields.

---

This sequence diagram represents the end-to-end process of updating a JSON field (specifically `userProfile`) within the Corpdesk API, as detailed in the provided documentation.

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant UC as UserController
    participant US as UserService
    participant SS as SessionService
    participant PS as ProfileServiceHelper
    participant DB as Database (via BaseService)

    Note over Client, DB: Request Initiation
    Client->>UC: POST /UpdateUserProfile (payload with jsonUpdate)
    UC->>US: updateUserProfile(req, res)

    Note over US, SS: Session & Context Setup
    US->>SS: getSessionDataExt(req, res, ignoreCache=true)
    SS-->>US: sessionDataExt

    Note over US, DB: Data Retrieval & Validation
    US->>DB: read (existingUserProfile)
    DB-->>US: existingUserProfile data

    US->>US: validateProfileData(existingUserProfile)

    alt Validation Successful
        US->>PS: modifyProfile(existingUserProfile, jsonUpdate)
    else Validation Failed / No Existing Profile
        Note right of US: Initialize with userProfileDefault & session data
        US->>PS: modifyProfile(userProfileDefault, jsonUpdate)
    end

    Note over PS, PS: JSON Merging Logic
    PS->>PS: findHandler(update.path)
    alt Context-Aware Handler Found
        PS->>PS: execute specific mutation handler
    else Default Path Update
        PS->>PS: JMorph.applyUpdates(profile, updates)
    end
    PS-->>US: modifiedUserProfile (JSON object)

    Note over US, DB: Persistence & Verification
    US->>US: Stringify modifiedUserProfile
    US->>DB: updateI (UserModel set user_profile)
    DB-->>US: updateRet

    US->>DB: read (fetch newProfile for verification)
    DB-->>US: newProfile data

    Note over US: Sanitize (remove sensitive fields)

    US->>Client: b.respond(req, res, {updateRet, newProfile})

```

### Key Logic Steps in the Pattern:

- **Request Encapsulation**: The process starts with an `ICdRequest` containing `jsonUpdate` instructions rather than the full object.
- **Conditional Merging**: The `UserService` checks for existing data via `existingUserProfile`. If data is invalid or missing, it initializes with `userProfileDefault`.
- **Decoupled JSON Manipulation**: The actual transformation of the JSON structure is handled by `ProfileServiceHelper`, which supports both standard `JMorph` path updates and specific context-aware handlers.
- **Post-Update Verification**: After calling `updateI`, the service re-fetches the profile to ensure the database state is synchronized and then sanitizes it (removing passwords/hashes) before returning it to the client.

---

**Summary Checklist for Developers:**

- [ ] Define the TypeScript interface for the JSON structure.
- [ ] Create a "Default" object for initializations.
- [ ] Implement the `read` and `update` methods in the Service using `ProfileServiceHelper`.
- [ ] Ensure the controller passes the `jsonUpdate` payload correctly.
- [ ] Add validation logic to prevent malformed or malicious JSON injections.

---

////////////////////////////////////////
Below is the Request.post payload.
The "jsonUpdate" property is being developed to be a json command for json update.
Its interface is JUpdateInstruction and its definition is also shared below.
The path should represent a node in the json hierarchy.
where the target node is an array, the path node is represented by a string enclosed in a bracket: ["<nonde-name>"].
This was designed sometime back.
The "jsonUpdate" instruction below represent a narative of:

1. Go to the node "fieldPermissions"/"userPermissions"/["consumerName"]
   Where the ["consumerName"] represent an array where you need to look for an array item identified by "consumerName".
   I designed this several months back.
   I am now thinking ["consumerName"] could be ambigous and perhaps should be [{"field": "consumerName"}].
   I would like you to comment on how the current code is working with ["consumerName"] then propose how we can adopt [{"field": "consumerName"}]
   The structure of JUpdateInstruction should be pricise, without ambiguity and scalable.
   If you find any idea that can help in reducing ambiguity and making the instruction clear and robust, you can share.
   I have included a number of related codes and references.

```json
{
  "ctx": "Sys",
  "m": "Moduleman",
  "c": "Consumer",
  "a": "UpdateConsumerProfile",
  "dat": {
    "f_vals": [
      {
        "query": {
          "update": null,
          "where": {
            "consumerId": 33
          }
        },
        "jsonUpdate": [
          {
            "path": ["fieldPermissions", "userPermissions", ["consumerName"]],
            "value": {
              "consumerId": 33,
              "field": "consumerName",
              "hidden": false,
              "read": true,
              "write": false,
              "execute": false
            }
          },
          {
            "path": ["fieldPermissions", "groupPermissions", ["consumerName"]],
            "value": {
              "groupId": 0,
              "field": "consumerName",
              "hidden": false,
              "read": true,
              "write": false,
              "execute": false
            }
          }
        ]
      }
    ],
    "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
  },
  "args": {}
}
```

```ts
export interface IJsonUpdate {
  modelField?; // name of the json column. Capacity to update multiple json columns in a given row
  path: any; // path to a target item in JSON data
  value: any; // value to apply to a tarteg item
  action: string; // CRUD option
}
```

```ts
// sys/utils/profile-service-helper.ts
import {
  IEntityMemberProfile,
  IProfileMutationHandler,
  IProfileSyncHandler,
} from "../base/i-base.js";
import { Logging } from "../base/winston.log.js";
import { IUserProfile } from "../user/models/user.model.js";
import { JMorph, JUpdateInstruction } from "./j-morph";
// import { IUserProfile } from "../models/profile/i-user-profile";
// import { IEntityMemberProfile } from "../models/profile/i-entity-member-profile";

export class ProfileServiceHelper {
  static logger = new Logging();
  static handlers: IProfileMutationHandler[] = [];
  static syncHandlers: IProfileSyncHandler[] = [];

  static registerHandler(handler: IProfileMutationHandler) {
    this.handlers.push(handler);
  }

  static findHandler(path: any[]) {
    return this.handlers.find((h) => h.supports(path));
  }

  static registerSyncHandler(handler: IProfileSyncHandler) {
    this.syncHandlers.push(handler);
  }

  static syncIfRequired(profile: any) {
    for (const handler of this.syncHandlers) {
      if (handler.canSync(profile)) {
        this.logger.logDebug(
          "ProfileServiceHelper::syncIfRequired()/handler:",
          handler.constructor.name
        );
        return handler.sync(profile);
      }
    }
    return profile;
  }

  /**
   * Compose an entity-member profile from a base user profile
   * and module-provided metadata.
   */
  static composeMemberProfile(
    userProfile: IUserProfile,
    context: {
      entityGuid: string;
      entityType: string;
      memberMeta?: any;
      roles?: any[];
      permissions?: any[];
    }
  ): IEntityMemberProfile {
    this.logger.logDebug("ProfileServiceHelper::composeMemberProfile", context);

    return {
      ...userProfile,
      entityGuid: context.entityGuid,
      entityType: context.entityType,
      memberMeta: context.memberMeta,
      roles: context.roles,
      permissions: context.permissions,
    };
  }

  /**
   * Apply JSON-like updates to a profile safely.
   */
  static applyUpdates<T>(profile: T, updates: JUpdateInstruction[]): T {
    this.logger.logDebug("ProfileServiceHelper::applyUpdates", updates);
    return JMorph.applyUpdates(profile, updates);
  }

  /**
   * The instructions below are from previous implementation.
   * Need to refactor them into context-aware handlers.
   * Modifies the profile based on the provided configuration.
   */

  /**
     *
     * Example of profileConfig
     * const profileConfig = [
            {
                path: ["memberMeta", "acl", "coopRole"],
                value: {
                    coopId: 1,
                    coopRole: [
                        { scope: CoopsAclScope.COOPS_MEMBER, geoLocationId: 101 }
                    ]
                },
                action: "create" // Could also be "update", "delete", "read"
            },
            {
                path: ["memberMeta", "acl", "coopRole"],
                value: {
                    coopId: 2,
                    coopRole: [
                        { scope: CoopsAclScope.COOPS_ADMIN, geoLocationId: 202 }
                    ]
                },
                action: "update"
            }
        ];

        ---------------------------------------------------------
        Usage:
        const updatedProfile = ProfileServiceHelper.modifyProfile(existingData, profileConfig);

     * @param existingData
     * @param profileDefaultConfig
     * @param permissionTypes
     * @returns
     */
  static async modifyProfile(
    existingData: any,
    profileConfig: JUpdateInstruction[]
  ) {
    this.logger.logDebug("ProfileServiceHelper::modifyProfile()/01");

    let updatedProfile = { ...existingData };

    for (const update of profileConfig) {
      const handler = this.findHandler(update.path);

      if (handler) {
        // Context-aware handling (coop, entity-member, etc.)
        updatedProfile = await handler.handle(updatedProfile, update);
      } else {
        // Default JSON morph behavior (unchanged)
        const jsonUpdate: JUpdateInstruction[] = [
          {
            path: update.path,
            value: update.value,
            action: update.action,
          },
        ];
        updatedProfile = JMorph.applyUpdates(updatedProfile, jsonUpdate);
      }
    }

    // Keep legacy sync behavior intact (for now)
    updatedProfile = this.syncIfRequired(updatedProfile);

    return updatedProfile;
  }

  /**
   * Remove sensitive fields before exposure.
   */
  static sanitizeProfile<T extends object>(
    profile: T,
    fields: string[] = ["password", "hash", "salt"]
  ): Partial<T> {
    const sanitized = { ...profile } as any;
    fields.forEach((f) => delete sanitized[f]);
    return sanitized;
  }

  /**
   * Project a user profile into another structure
   * without mutating original data.
   */
  static project<T, R>(source: T, projector: (src: T) => R): R {
    return projector(source);
  }
}
```

```ts
// src/CdApi/sys/utils/j-morph.ts
/**
 * Author G. Oremo
 * 3rd April 2025
 *
 * JMorph - JSON Modification Utility
 *
 * This class provides a universal way to apply structured modification instructions to JSON data.
 * It supports the following operations:
 * - Create: Adds new data to a JSON structure.
 * - Read: Retrieves data based on a given path.
 * - Update: Modifies existing data.
 * - Delete: Removes data.
 *
 * The path field in JUpdateInstruction defines where the modification should occur.
 * Special rules apply for handling arrays:
 * - If modifying an array, a key must be specified using the ["<key>"] notation.
 * - If no key is provided, it is treated as a replacement request for the entire array.
 * - If an update operation is performed on an array without a key, an error will be thrown.
 *
 * Example usage:
 * const jsonData = { <JSON data as provided > };
 * const jsonUpdate: JUpdateInstruction[] = [ <JSON updates as provided> ];
 * const updatedData = JMorph.applyUpdates(jsonData, jsonUpdate);
 * this.logger.logDebug(updatedData);
 */

import { Logging } from "../base/winston.log.js";
import { safeStringify } from "./safe-stringify.js";

export interface JUpdateInstruction {
  path: any[];
  value: any;
  action: "create" | "read" | "update" | "delete";
}

export class JMorph {
  static logger: Logging = new Logging();
  /**
   * Applies a list of update instructions to the given JSON data.
   * @param jsonData - The JSON object to be modified.
   * @param jsonUpdate - An array of update instructions.
   * @returns The modified JSON data.
   */
  static applyUpdates(jsonData: any, jsonUpdate: JUpdateInstruction[]): any {
    for (const instruction of jsonUpdate) {
      this.applyUpdate(jsonData, instruction);
    }
    return jsonData;
  }

  /**
   * Applies a single update instruction to the JSON data.
   * @param jsonData - The JSON object to be modified.
   * @param instruction - The update instruction.
   */
  private static applyUpdate(
    jsonData: any,
    instruction: JUpdateInstruction
  ): void {
    this.logger.logDebug("JMorph::applyUpdate()/01");
    this.logger.logDebug(
      "JMorph::applyUpdate()/jsonData:",
      JSON.stringify(jsonData)
    );
    this.logger.logDebug(
      "JMorph::applyUpdate()/instruction:",
      JSON.stringify(instruction)
    );

    const { path, value, action } = instruction;
    this.logger.logDebug("JMorph::applyUpdate()/02");

    let target = jsonData;

    for (let i = 0; i < path.length - 1; i++) {
      this.logger.logDebug(`JMorph::applyUpdate()/03/${i}`);
      let key = path[i];

      if (Array.isArray(key)) {
        this.logger.logDebug(
          `JMorph::applyUpdate()/Error: Array Detected at ${i}:`,
          key
        );
        throw new Error(
          `Invalid path at ${i}: Arrays cannot be used as keys directly.`
        );
      }

      if (!(key in target)) {
        this.logger.logDebug(
          `JMorph::applyUpdate()/Key missing: Creating ${key} at level ${i}`
        );
        target[key] = typeof path[i + 1] === "number" ? [] : {};
      }

      target = target[key]; // Move deeper into the object

      if (target === undefined) {
        this.logger.logDebug(
          `JMorph::applyUpdate()/Undefined target at level ${i}`
        );
        throw new Error(
          `Path error: ${key} does not exist in the provided JSON structure.`
        );
      }
    }

    const lastKey = path[path.length - 1];
    this.logger.logDebug("JMorph::applyUpdate()/target:", target);
    this.logger.logDebug("JMorph::applyUpdate()/lastKey:", lastKey);

    if (Array.isArray(target) && !Array.isArray(lastKey)) {
      this.logger.logDebug(
        "JMorph::applyUpdate()/Error: Attempting to modify an array without key reference"
      );
      throw new Error(
        `Cannot update array at '${path.join(
          "."
        )}' without specifying a unique identifier.`
      );
    }

    // Delegate actions to separate methods
    switch (action) {
      case "create":
        JMorph.createEntry(target, lastKey, value);
        break;
      case "update":
        JMorph.updateEntry(target, lastKey, value);
        break;
      case "delete":
        JMorph.deleteEntry(target, lastKey);
        break;
      default:
        JMorph.createEntry(target, lastKey, value);
    }

    this.logger.logDebug("JMorph::applyUpdate()/Completed");
    this.logger.logDebug("JMorph::applyUpdate()/target2:", target);
  }

  /**
   *
   * @param target
   * @param key
   * @param value
   */
  private static createEntry(target: any, lastKey: string, value: any): void {
    this.logger.logDebug("JMorph::createEntry()/target:", target);
    this.logger.logDebug("JMorph::createEntry()/lastKey:", lastKey);
    this.logger.logDebug("JMorph::createEntry()/value:", value);

    if (Array.isArray(target)) {
      this.logger.logDebug(
        `JMorph::createEntry() - Target is array. Pushing new value`
      );
      target.push(value);
    } else if (typeof target === "object" && target !== null) {
      this.logger.logDebug(
        `JMorph::createEntry() - Target is object. Assigning property`
      );
      target[lastKey] = value;
    } else {
      this.logger.logError(
        "JMorph::createEntry() - Target is neither array nor object"
      );
      throw new Error(
        "Cannot create entry: Target is neither array nor object."
      );
    }
  }

  private static updateEntry(target: any, key: string, value: any): void {
    this.logger.logDebug(`JMorph::updateEntry()/Updating data at ${key}`);
    target[key] = value;
  }

  private static deleteEntry(target: any, key: string): void {
    this.logger.logDebug(`JMorph::deleteEntry()/Deleting data at ${key}`);
    delete target[key];
  }

  /**
   * Handles modifications to an array field in the JSON structure.
   * @param target - The target array.
   * @param key - The unique key to identify array items.
   * @param value - The new value to be applied.
   * @param action - The type of modification: create, update, delete, or read.
   */
  private static modifyArray(
    target: any[],
    key: string,
    value: any,
    action: string
  ): void {
    if (!Array.isArray(target)) return;

    switch (action) {
      case "create":
        target.push(value);
        break;
      case "update":
        const index = target.findIndex((item) => item[key] === value[key]);
        if (index !== -1) {
          target[index] = value;
        }
        break;
      case "delete":
        target = target.filter((item) => item[key] !== value[key]);
        break;
      case "read":
        this.logger.logDebug(target.find((item) => item[key] === value[key]));
        break;
    }
  }

  /**
   * Handles modifications to an object field in the JSON structure.
   * @param target - The target object.
   * @param key - The key of the field to be modified.
   * @param value - The new value to be applied.
   * @param action - The type of modification: create, update, delete, or read.
   */
  private static modifyObject(
    target: any,
    key: string,
    value: any,
    action: string
  ): void {
    switch (action) {
      case "create":
      case "update":
        target[key] = value;
        break;
      case "delete":
        delete target[key];
        break;
      case "read":
        this.logger.logDebug(target[key]);
        break;
    }
  }
}
```

```log
[12/27/2025, 6:30:48 PM] [DEBUG]: [ProfileServiceHelper::modifyProfile()] 01 [CONTEXT] -> {}
[12/27/2025, 6:30:48 PM] [DEBUG]: [ProfileServiceHelper::modifyProfile()] existingData: [CONTEXT] ->
{
  shellConfig: {
    splash: {
      path: '/splashscreens/corpdesk-default.html',
      enabled: true,
      minDuration: 3400
    },
    appName: 'Corpdesk PWA',
    logLevel: 'debug',
    uiConfig: {
      defaultThemeId: 'dark',
      uiSystemBasePath: '/assets/ui-systems/',
      defaultUiSystemId: 'bootstrap-538',
      defaultFormVariant: 'standard'
    },
    envConfig: {
      appId: '',
      wsMode: 'sio',
      apiHost: 'https://localhost',
      sioHost: 'https://localhost',
      consumer: 'ACME_CORP',
      logLevel: 'debug',
      shellHost: 'https://localhost',
      apiOptions: { headers: { 'Content-Type': 'application/json' } },
      production: true,
      pushConfig: {
        sio: { enabled: true },
        wss: { enabled: false },
        pusher: { apiKey: '', enabled: false, options: [Object] }
      },
      sioOptions: {
        path: '/socket.io',
        secure: true,
        transports: [ 'websocket', 'polling' ]
      },
      wsEndpoint: 'wss://localhost:3000',
      apiEndpoint: 'https://localhost:3001/api',
      clientAppId: 2,
      defaultauth: 'cd-auth',
      initialPage: 'dashboard',
      sioEndpoint: 'https://localhost:3002',
      clientAppGuid: 'ca0fe39f-92b2-484d-91ef-487d4fc462a2',
      clientContext: {
        entity: 'ASDAP',
        clientAppId: 2,
        consumerToken: 'B0B3DA99-1859-A499-90F6-1E3F69575DCD'
      },
      SOCKET_IO_PORT: 3002,
      USER_RESOURCES: 'https://assets.corpdesk.com/user-resources',
      mfManifestPath: '/assets/mf.manifest.json'
    },
    appVersion: '1.0.0',
    themeConfig: {
      accessibleThemes: [ 'default', 'dark', 'contrast' ],
      currentThemePath: '/themes/default/theme.json'
    },
    fallbackTitle: 'Corpdesk PWA',
    appDescription: 'Corpdesk PWA',
    defaultModulePath: 'sys/cd-user'
  },
  fieldPermissions: {
    userPermissions: [
      {
        read: true,
        field: 'consumerName',
        write: true,
        hidden: false,
        userId: 0,
        execute: false
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        consumerId: 33
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        consumerId: 33
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        consumerId: 33
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        consumerId: 33
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        consumerId: 33
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        consumerId: 33
      }
    ],
    groupPermissions: [
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      },
      {
        read: true,
        field: 'consumerName',
        write: false,
        hidden: false,
        execute: false,
        groupId: 0
      }
    ]
  }
}
[12/27/2025, 6:30:48 PM] [DEBUG]: [ProfileServiceHelper::modifyProfile()] profileConfig: [CONTEXT] ->
[
  {
    path: [ 'fieldPermissions', 'userPermissions', [ 'consumerName' ] ],
    value: {
      consumerId: 33,
      field: 'consumerName',
      hidden: false,
      read: true,
      write: false,
      execute: false
    }
  },
  {
    path: [ 'fieldPermissions', 'groupPermissions', [ 'consumerName' ] ],
    value: {
      groupId: 0,
      field: 'consumerName',
      hidden: false,
      read: true,
      write: false,
      execute: false
    }
  }
]
```

---

## References:

In the user-model, there is a json field userProfile:IUserProfile.
Refer to src/CdApi/sys/user/models/user.model.ts below for details.
Illustration 1-4 shows the general sequence of processing points.
Illustration 5 and 6 are interface references.

Illustration 1:
request payload (Request.post)

```json
{
  "ctx": "Sys",
  "m": "User",
  "c": "User",
  "a": "UpdateUserProfile",
  "dat": {
    "f_vals": [
      {
        "query": {
          "update": null,
          "where": {
            "userId": 1010
          }
        },
        "jsonUpdate": [
          {
            "path": ["fieldPermissions", "userPermissions", ["userName"]],
            "value": {
              "userId": 1010,
              "field": "userName",
              "hidden": false,
              "read": true,
              "write": false,
              "execute": false
            }
          },
          {
            "path": ["fieldPermissions", "groupPermissions", ["userName"]],
            "value": {
              "groupId": 0,
              "field": "userName",
              "hidden": false,
              "read": true,
              "write": false,
              "execute": false
            }
          }
        ]
      }
    ],
    "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
  },
  "args": {}
}
```

Illustration 2:

```ts
// src/CdApi/sys/user/controllers/user.controller.ts

export class UserController {
  async UpdateUserProfile(req: Request, res: Response) {
    console.log("UserController::UpdateUserProfile()/01");
    try {
      console.log("UserController::UpdateUserProfile()/02");
      await this.svUser.updateUserProfile(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "UserController::UpdateUserProfile");
    }
  }
}
```

Illustration 3:

```ts
// src/CdApi/sys/user/services/user.service.ts

export class UserService {
  async updateUserProfile(req: Request, res: Response): Promise<void> {
    try {
      // note that 'ignoreCache' is set to true because old data may introduce confussion
      const svSess = new SessionService();
      const sessionDataExt: ISessionDataExt = await svSess.getSessionDataExt(
        req,
        res,
        true
      );
      this.logger.logDebug(
        "UserService::updateCurrentUserProfile()/sessionDataExt:",
        sessionDataExt
      );

      const requestQuery: IQuery = (req as any).post.dat.f_vals[0].query;
      const jsonUpdate = (req as any).post.dat.f_vals[0].jsonUpdate;
      let modifiedUserProfile = {} as IUserProfile;
      let strUserProfile = "{}";

      const existingUserProfile = await this.existingUserProfile(
        req,
        res,
        sessionDataExt.currentUser.userId
      );
      this.logger.logDebug(
        "UserService:updateCurrentUserProfile()/existingUserProfile:",
        existingUserProfile
      );

      if (await this.validateProfileData(req, res, existingUserProfile)) {
        /*
                - if not null and is valid data
                    - use jsonUpdate to update currentUserProfile
                        use the method modifyUserProfile(existingData: IUserProfile, jsonUpdate): string
                    - use session data to modify 'userData' in the default user profile
                    -
                */
        this.logger.logDebug("UserService::updateUserProfile()/01");
        this.logger.logDebug(
          "UserService::updateCurrentUserProfile()/jsonUpdate:",
          jsonUpdate
        );
        this.logger.logDebug(
          "UserService::updateCurrentUserProfile()/existingUserProfile:",
          existingUserProfile
        );
        modifiedUserProfile = await this.modifyProfile(
          existingUserProfile,
          jsonUpdate
        );
        this.logger.logDebug(
          "UserService::updateUserProfile()/strUserProfile2:",
          modifiedUserProfile
        );
        strUserProfile = JSON.stringify(modifiedUserProfile);
      } else {
        /*
                - if null or invalid,
                    - take the default json data defined in the UserModel,
                    - update userData using sessionData, then
                    - do update based on given jsonUpdate in the api request
                    - converting to string and then updating the userProfile field in the row/s defined in query.where property.
                */
        this.logger.logDebug("UserService::updateUserProfile()/021");
        const { password, userProfile, ...filteredUserData } =
          sessionDataExt.currentUser;
        userProfileDefault.userData = filteredUserData;
        this.logger.logDebug(
          "UserService::updateUserProfile()/userProfileDefault:",
          userProfileDefault
        );
        modifiedUserProfile = (await this.modifyProfile(
          userProfileDefault,
          jsonUpdate
        )) as IUserProfile;
        // the update should not contain userData
        if ("userData" in modifiedUserProfile) {
          delete modifiedUserProfile.userData;
        }

        this.logger.logDebug(
          "UserService::updateUserProfile()/modifiedUserProfile:",
          modifiedUserProfile
        );
        strUserProfile = JSON.stringify(modifiedUserProfile);
      }

      this.logger.logDebug("UserService::updateUserProfile()/03");
      requestQuery.update = { userProfile: strUserProfile };
      this.logger.logDebug(
        "UserService::updateUserProfile()/requestQuery:",
        JSON.stringify(requestQuery)
      );

      // update user profile
      const serviceInput: IServiceInput<any> = {
        serviceInstance: this,
        serviceModel: UserModel,
        docName: "UserService::updateUserProfile",
        dSource: 1,
        cmd: {
          action: "update",
          query: requestQuery,
        },
      };
      this.logger.logDebug(
        "UserService::updateUserProfile()/serviceInput:",
        serviceInput
      );
      // const ret = await this.b.updateJSONColumn(req, res, serviceInput)
      const updateRet = await this.updateI(req, res, serviceInput);
      const newProfile: IUserProfile[] = await this.existingUserProfile(
        req,
        res,
        requestQuery.where.userId
      );
      this.logger.logDebug(
        "UserService::updateUserProfile()/newProfile1:",
        JSON.stringify(newProfile)
      );

      /**
       * No password is droped from the payload
       */
      if ("userData" in newProfile[0]) {
        if ("password" in newProfile[0].userData) {
          delete newProfile[0].userData.password;
        }
      }

      this.logger.logDebug(
        "UserService::updateUserProfile()/newProfile2:",
        JSON.stringify(newProfile)
      );
      const ret = {
        updateRet: updateRet,
        newProfile: newProfile,
      };

      // Respond with the retrieved profile data
      this.b.cdResp.data = ret;
      return await this.b.respond(req, res);
    } catch (e: any) {
      this.b.err.push(e.toString());
      const i = {
        messages: this.b.err,
        code: "UserService:updateUserProfile",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }

  async validateProfileData(req, res, profileData: any): Promise<boolean> {
    this.logger.logDebug(
      "UserService::validateProfileData()/profileData:",
      profileData
    );
    // const profileData: IUserProfile = updateData.update.userProfile
    // this.logger.logDebug("UserService::validateProfileData()/profileData:", profileData)
    // Check if profileData is null or undefined
    if (!profileData) {
      this.logger.logDebug("UserService::validateProfileData()/01");
      return false;
    }

    // Validate that the required fields of IUserProfile exist
    if (!profileData.fieldPermissions || !profileData.userData) {
      this.logger.logDebug("UserService::validateProfileData()/02");
      return false;
    }

    // Example validation for bio length
    if (profileData.bio && profileData.bio.length > 500) {
      this.logger.logDebug("UserService::validateProfileData()/03");
      const e = "Bio data is too long";
      this.b.err.push(e);
      const i = {
        messages: this.b.err,
        code: "UserService:validateProfileData",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      return false; // Bio is too long
    }
    return true;
  }

  async modifyProfile(existingData, profileConfig) {
    return await ProfileServiceHelper.modifyProfile(
      existingData,
      profileConfig
    );
  }

  async existingUserProfile(req, res, cuid) {
    this.logger.logDebug(`UserServices::existingUserProfile())/cuid:${cuid}`);
    const si: IServiceInput<any> = {
      serviceInstance: this,
      serviceModel: UserModel,
      docName: "UserService::existingUserProfile",
      dSource: 1,
      cmd: {
        action: "find",
        query: { select: ["userProfile"], where: { userId: cuid } },
      },
      // mapping: { profileField: "userProfile" },
    };
    return this.b.read(req, res, si);
  }
}
```

Illustration 4:

```ts
// sys/utils/profile-service-helper.ts

export class ProfileServiceHelper {
  static logger = new Logging();
  static handlers: IProfileMutationHandler[] = [];
  static syncHandlers: IProfileSyncHandler[] = [];

  static registerHandler(handler: IProfileMutationHandler) {
    this.handlers.push(handler);
  }

  static findHandler(path: any[]) {
    return this.handlers.find((h) => h.supports(path));
  }

  static registerSyncHandler(handler: IProfileSyncHandler) {
    this.syncHandlers.push(handler);
  }

  static syncIfRequired(profile: any) {
    for (const handler of this.syncHandlers) {
      if (handler.canSync(profile)) {
        this.logger.logDebug(
          "ProfileServiceHelper::syncIfRequired()/handler:",
          handler.constructor.name
        );
        return handler.sync(profile);
      }
    }
    return profile;
  }

  /**
   * Compose an entity-member profile from a base user profile
   * and module-provided metadata.
   */
  static composeMemberProfile(
    userProfile: IUserProfile,
    context: {
      entityGuid: string;
      entityType: string;
      memberMeta?: any;
      roles?: any[];
      permissions?: any[];
    }
  ): IEntityMemberProfile {
    this.logger.logDebug("ProfileServiceHelper::composeMemberProfile", context);

    return {
      ...userProfile,
      entityGuid: context.entityGuid,
      entityType: context.entityType,
      memberMeta: context.memberMeta,
      roles: context.roles,
      permissions: context.permissions,
    };
  }

  /**
   * Apply JSON-like updates to a profile safely.
   */
  static applyUpdates<T>(profile: T, updates: JUpdateInstruction[]): T {
    this.logger.logDebug("ProfileServiceHelper::applyUpdates", updates);
    return JMorph.applyUpdates(profile, updates);
  }

  /**
   * The instructions below are from previous implementation.
   * Need to refactor them into context-aware handlers.
   * Modifies the profile based on the provided configuration.
   */

  /**
     *
     * Example of profileConfig
     * const profileConfig = [
            {
                path: ["memberMeta", "acl", "coopRole"],
                value: {
                    coopId: 1,
                    coopRole: [
                        { scope: CoopsAclScope.COOPS_MEMBER, geoLocationId: 101 }
                    ]
                },
                action: "create" // Could also be "update", "delete", "read"
            },
            {
                path: ["memberMeta", "acl", "coopRole"],
                value: {
                    coopId: 2,
                    coopRole: [
                        { scope: CoopsAclScope.COOPS_ADMIN, geoLocationId: 202 }
                    ]
                },
                action: "update"
            }
        ];

        ---------------------------------------------------------
        Usage:
        const updatedProfile = ProfileServiceHelper.modifyProfile(existingData, profileConfig);

     * @param existingData
     * @param profileDefaultConfig
     * @param permissionTypes
     * @returns
     */
  static async modifyProfile(existingData: any, profileConfig: any[]) {
    this.logger.logDebug("ProfileServiceHelper::modifyProfile()/01");

    let updatedProfile = { ...existingData };

    for (const update of profileConfig) {
      const handler = this.findHandler(update.path);

      if (handler) {
        // Context-aware handling (coop, entity-member, etc.)
        updatedProfile = await handler.handle(updatedProfile, update);
      } else {
        // Default JSON morph behavior (unchanged)
        const jsonUpdate: JUpdateInstruction[] = [
          {
            path: update.path,
            value: update.value,
            action: update.action,
          },
        ];
        updatedProfile = JMorph.applyUpdates(updatedProfile, jsonUpdate);
      }
    }

    // Keep legacy sync behavior intact (for now)
    updatedProfile = this.syncIfRequired(updatedProfile);

    return updatedProfile;
  }

  /**
   * Remove sensitive fields before exposure.
   */
  static sanitizeProfile<T extends object>(
    profile: T,
    fields: string[] = ["password", "hash", "salt"]
  ): Partial<T> {
    const sanitized = { ...profile } as any;
    fields.forEach((f) => delete sanitized[f]);
    return sanitized;
  }

  /**
   * Project a user profile into another structure
   * without mutating original data.
   */
  static project<T, R>(source: T, projector: (src: T) => R): R {
    return projector(source);
  }
}
```

Illustration 5:

```ts
// src/CdApi/sys/base/i-base.ts

export interface ICdRequest {
  ctx: string; // can be either "Sys" or "App"
  m: string; // target module name. Note that at the source codes, the full name has "Module" word following the given name here.
  c: string; // target controler name. Note that at the source codes, the full name has "Controller" word following the given name here.
  a: string; // target action name
  dat: EnvelopDat; // payload data
  args: any | null; // for future or forseable extension. Was set at design time but has not been used so far. Recommended to be kept as is
}

export interface EnvelopDat {
  f_vals: EnvelopFValItem[]; // settings for the command. The array dimension was meant to have capacity for sending multiple commands in the future
  token: string | null; // session token.
}

export interface EnvelopFValItem {
  query?: IQuery; // see  IQuery notes
  data?: any; // set according to the interface of a given Corpdesk controller interface. This is synonimous with model of a given entity targeting a database table or similar
  extData?: any; // for use in scenario where extra data is used to complete the command. For example when the target action need pre or post process. The details are set by develper at the controller action
  /**
   * Developer-specific objects (like cdObj, userObj, etc.)
   * Any additional property is allowed here.
   */
  [key: string]: any;
}

export interface IQuery {
  select?: string[];
  update?: object;
  where: IQueryWhere;
  jsonUpdate?: IJsonUpdate[];
  distinct?: boolean;
  take?: number;
  skip?: number;
  jFilters?: IJFilter[];
  order?: any;
  class?: string;
  extData?: any; // any extra data
}

// Recursive support for nested 'andWhere' and 'orWhere'
export interface IQueryWhere {
  andWhere?: Array<IQueryWhere | { [field: string]: any }>;
  orWhere?: Array<IQueryWhere | { [field: string]: any }>;

  // legacy-compatible flat conditions
  [field: string]: any;
}

// custom json update
export interface IJsonUpdate {
  modelField?; // name of the json column. Capacity to update multiple json columns in a given row
  path: any; // path to a target item in JSON data
  value: any; // value to apply to a tarteg item
}

// json field filter
export interface IJFilter {
  jField: string;
  jPath: string;
  pathValue: any;
}
```

Illustration 6:

```ts
// src/CdApi/sys/user/models/user.model.ts

@Entity({
  name: "user",
  synchronize: false,
})
// @CdModel
export class UserModel {
  b?: BaseService;

  @PrimaryGeneratedColumn({
    name: "user_id",
  })
  userId?: number;

  @Column({
    name: "user_guid",
    length: 36,
    default: uuidv4(),
  })
  userGuid?: string;

  @Column("varchar", {
    name: "user_name",
    length: 50,
    nullable: true,
  })
  userName: string;

  @Column("char", {
    name: "password",
    length: 60,
    default: null,
  })
  password?: string;

  @Column("varchar", {
    length: 60,
    unique: true,
    nullable: true,
  })
  @IsEmail()
  email?: string;

  @Column({
    name: "company_id",
    default: null,
  })
  // @IsInt()
  companyId?: number;

  @Column({
    name: "doc_id",
    default: null,
  })
  // @IsInt()
  docId?: number;

  @Column({
    name: "mobile",
    default: null,
  })
  mobile?: string;

  @Column({
    name: "gender",
    default: null,
  })
  gender?: number;

  @Column({
    name: "birth_date",
    default: null,
  })
  // @IsDate()
  birthDate?: Date;

  @Column({
    name: "postal_addr",
    default: null,
  })
  postalAddr?: string;

  @Column({
    name: "f_name",
    default: null,
  })
  fName?: string;

  @Column({
    name: "m_name",
    default: null,
  })
  mName?: string;

  @Column({
    name: "l_name",
    default: null,
  })
  lName?: string;

  @Column({
    name: "national_id",
    default: null,
  })
  // @IsInt()
  nationalId?: number;

  @Column({
    name: "passport_id",
    default: null,
  })
  // @IsInt()
  passportId?: number;

  @Column({
    name: "user_enabled",
    default: null,
  })
  userEnabled?: boolean;

  @Column("char", {
    name: "zip_code",
    length: 5,
    default: null,
  })
  zipCode?: string;

  @Column({
    name: "activation_key",
    length: 36,
    default: uuidv4(),
  })
  activationKey?: string;

  @Column({
    name: "user_type_id",
    default: null,
  })
  userTypeId?: number;

  @Column({
    name: "user_profile",
    default: null,
  })
  // userProfile?: string | ObjectLiteral;
  userProfile?: string;

  @OneToMany((type) => DocModel, (doc) => doc.user) // note: we will create user property in the Docs class
  docs?: DocModel[];

  // HOOKS
  @BeforeInsert()
  @BeforeUpdate()
  async validate?() {
    await validateOrReject(this);
  }
}

export interface IUserProfileAccess {
  userPermissions: IProfileUserAccess[];
  groupPermissions: IProfileGroupAccess[];
}

/**
 * Improved versin should have just one interface and
 * instead of userId or groupId, cdObjId is applied.
 * This would then allow any object permissions to be set
 * Automation and 'role' concept can then be used to manage permission process
 */
export interface IProfileUserAccess {
  userId: number;
  hidden: boolean;
  field: string;
  read: boolean;
  write: boolean;
  execute: boolean;
}

export interface IProfileGroupAccess {
  groupId: number;
  field: string;
  hidden: boolean;
  read: boolean;
  write: boolean;
  execute: boolean;
}

export interface IUserProfile {
  fieldPermissions: IUserProfileAccess;
  avatar?: object; //
  userData: UserModel;
  areasOfInterest?: string[];
  bio?: string;
  affiliatedInstitutions?: string[];
  following?: string[]; // Limit to X entries (e.g., 1000) to avoid abuse
  followers?: string[]; // Limit to X entries (e.g., 1000)
  friends?: string[]; // Limit to X entries (e.g., 500)
  groups?: string[]; // Limit to X entries (e.g., 100)
  shellConfig?: IUserShellConfig;
}

export interface IUserShellConfig extends IShellConfig {
  /** Flags that user can personalize or not */
  personalizationEnabled?: boolean;

  /**
   * A user may optionally override UI system/theme if allowed by consumer.
   */
  userPreferences?: {
    uiSystemId?: string;
    themeId?: string;
    formVariant?: string;
  };
}

export const profileDefaultConfig = [
  {
    path: ["fieldPermissions", "userPermissions", ["userName"]],
    value: {
      userId: 1000,
      field: "userName",
      hidden: false,
      read: true,
      write: false,
      execute: false,
    },
  },
  {
    path: ["fieldPermissions", "groupPermissions", ["userName"]],
    value: {
      groupId: 0,
      field: "userName",
      hidden: false,
      read: true,
      write: false,
      execute: false,
    },
  },
];

/**
 * the data below can be managed under with 'roles'
 * there needs to be a function that set the default 'role' for a user
 */
export const userProfileDefault: IUserProfile = {
  avatar: {
    url: `https://${config.http.hostName}/assets/images/users/avatar-anon.jpg`,
  },
  fieldPermissions: {
    /**
     * specified permission setting for given users to specified fields
     */
    userPermissions: [
      {
        userId: 1000,
        field: "userName",
        hidden: false,
        read: true,
        write: false,
        execute: false,
      },
    ],
    groupPermissions: [
      {
        groupId: 0, // "_public"
        field: "userName",
        hidden: false,
        read: true,
        write: false,
        execute: false,
      },
    ],
  },
  userData: {
    userName: "",
    fName: "",
    lName: "",
  },
};
```

//////////////////////////////////////////////

I am reviewing your proposal:
The example you have given sugge

```json
{
  "path": [
    "fieldPermissions",
    "userPermissions",
    { "field": "userId", "value": 1010 },
    "read"
  ],
  "value": true,
  "action": "update"
}
```

```json
{
  "ctx": "Sys",
  "m": "Moduleman",
  "c": "Consumer",
  "a": "UpdateConsumerProfile",
  "dat": {
    "f_vals": [
      {
        "query": {
          "update": null,
          "where": {
            "consumerId": 33
          }
        },
        "jsonUpdate": [
          {
            "path": [
              "fieldPermissions",
              "userPermissions",
              { "field": "userId", "value": 1010 },
              "read"
            ],
            "value": true,
            "action": "update"
          },
          {
            "path": [
              "fieldPermissions",
              "groupPermissions",
              { "field": "groupId", "value": 6 },
              "read"
            ],
            "value": true,
            "action": "update"
          }
        ]
      }
    ],
    "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
  },
  "args": {}
}
```

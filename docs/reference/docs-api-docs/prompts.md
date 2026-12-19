a

//////////////////////////////

Attached are document that explains some cd-api components.
Note that the same cocepts apply accross corpdesk echosystem.

///////////////////////////////
We first need to develop or modify existing module
I would like to use user module as an example to take you through what it take to develop a cd-api module.
Most of them are things we have discussed.
First the module layout.
Note that it is a triad-folder pattern.
You will also notice user houses controllers, models and services for group and goup-members.

Note that we try to add a comment the suggest and example of the ICdRequest sample for the benefit of developers.

NB: Because of limit of amount of text I can post. I will share the controller, model and service in bits.

```sh
emp-12@emp-12 ~/c/cd-api (main)> tree src/CdApi/sys/user/
src/CdApi/sys/user/
├── controllers
│   ├── group.controller.ts
│   ├── group-invitation.controller.ts
│   ├── group-member.controller.ts
│   └── user.controller.ts
├── models
│   ├── group-invitation.model.ts
│   ├── group-invitation-type.model.ts
│   ├── group-member.model.ts
│   ├── group-member-view.model.ts
│   ├── group.model.ts
│   ├── group-type.model.ts
│   ├── registerNotifTemplate.ts
│   ├── session.model.ts
│   ├── user.model.ts
│   └── user-view.model.ts
├── notes
├── services
│   ├── group-invitation.service.ts
│   ├── group-member.service.ts
│   ├── group.service.ts
│   ├── session.service.ts
│   └── user.service.ts
└── userConfig.ts

4 directories, 21 files
emp-12@emp-12 ~/c/cd-api (main)> 
```

```ts
import { BaseService } from '../../base/base.service.js';
import { CdController } from '../../base/cd.controller.js';
import { Logging } from '../../base/winston.log.js';
import { UserService } from '../services/user.service.js';

export class UserController extends CdController {
    logger: Logging;
    b: BaseService;
    svUser: UserService;
    constructor() {
        super();

        this.b = new BaseService();
        this.svUser = new UserService();
        this.logger = new Logging();
    }

    /**
     * {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "Login",
            "dat": {
                "f_vals": [
                    {
                        "data": {
                            "userName": "jondoo",
                            "password": "iiii",
                            "consumerGuid": "B0B3DA99-1859-A499-90F6-1E3F69575DCD"
                        }
                    }
                ],
                "token": ""
            },
            "args": null
        }
     * @param req
     * @param res
     */
    async Login(req: Request, res: Response) {
        this.logger.logInfo('starting Login()')
        try {
            await this.svUser.auth(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserService:Login');
        }
    }

    /**
     * {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "Register",
            "dat": {
                "f_vals": [
                    {
                        "data":{
                            "userName": "goremo05",
                            "email":"goremo05@gmail.com",
                            "password": "yrhuiak",
                            "consumerGuid":"B0B3DA99-1859-A499-90F6-1E3F69575DCD" // all clients must have consumer guid which pegs them to a given company
                        }
                    }
                ],
                "token": ""
            },
            "args": {}
        }
     * @param req
     * @param res
     */
    async Register(req: Request, res: Response) {
        try {
            await this.svUser.create(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserService:Register');
        }
    }

    /**
     * {
          "ctx": "Sys",
          "m": "User",
          "c": "User",
          "a": "ActivateUser",
          "dat": {
              "f_vals": [
                  {
                      "query": {
                          "userId": 13,
                          "userGuid": "abdd"
                      }
                  }
              ],
              "token": "mT6blaIfqWhzNXQLG8ksVbc1VodSxRZ8lu5cMgda"
          },
          "args": null
      }
     * @param req
     * @param res
     */
    async ActivateUser(req: Request, res: Response) {
        try {
            await this.svUser.activateUser(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserService:Register');
        }
    }



    // {
    //     "ctx": "Sys",
    //     "m": "User",
    //     "c": "User",
    //     "a": "Get",
    //     "dat": {
    //         "f_vals": [
    //             {
    //                 "query": {
    //                     "where": {
    //                         "userGuid": "86faa6df-358b-4e32-8a66-d133921da9fe"
    //                     }
    //                 }
    //             }
    //         ],
    //         "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
    //     },
    //     "args": {}
    // }
    async Get(req: Request, res: Response) {
        try {
            await this.svUser.getUser(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:Get');
        }
    }

    /**
     * 
     * {
        "ctx": "Sys",
        "m": "Moduleman",
        "c": "User",
        "a": "GetType",
        "dat": {
            "f_vals": [
                {
                    "query": {
                        "where": {}
                    }
                }
            ],
            "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
        },
        "args": null
    }
    async GetType(req: Request, res: Response) {
        try {
            await this.svUser.getUserTypeCount(req, res);
        } catch (e: any) {
            this.b.serviceErr(req, res, e, 'UserController:Get');
        }
    }

    {
        "ctx": "Sys",
        "m": "User",
        "c": "User",
        "a": "GetCount",
        "dat": {
            "f_vals": [
                {
                    "query": {
                        "select": [
                            "userName",
                            "userGuid"
                        ],
                        "where": {},
                        "take": 5,
                        "skip": 0
                    }
                }
            ],
            "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
        },
        "args": null
    }
     * @param req 
     * @param res 
     */
    async GetCount(req: Request, res: Response) {
        try {
            // await this.svUser.getUserCount(req, res);
            await this.svUser.getUserQB(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:GetCount');
        }
    }


    async GetUserProfile(req: Request, res: Response) {
        try {
            await this.svUser.getUserProfile(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:getUserProfile');
        }
    }

    // /**
    //  * {
    //         "ctx": "Sys",
    //         "m": "Moduleman",
    //         "c": "User",
    //         "a": "Update",
    //         "dat": {
    //             "f_vals": [
    //                 {
    //                     "query": {
    //                         "update": {
    //                             "consumer-resourceName": "/corp-deskv1.2.1.2/system/modules/comm/controllers"
    //                         },
    //                         "where": {
    //                             "consumer-resourceId": 45762
    //                         }
    //                     }
    //                 }
    //             ],
    //             "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
    //         },
    //         "args": {}
    //     }
    //  * @param req
    //  * @param res
    //  */
    async Update(req: Request, res: Response) {
        console.log('UserController::Update()/01');
        try {
            console.log('UserController::Update()/02');
            await this.svUser.update(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:Update');
        }
    }

    /**
     * To test regiser a new user as below the followed by the update of
     * the password in the script that follows the one below:
     * 
     * /////////////////////////////////////////////////////////////////////////////////////////
        // 1. create new user
        /////////////////////////////////////////////////////////////////////////////////////////
     * {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "Register",
            "dat": {
                "f_vals": [
                    {
                        "data": {
                            "userName": "goremo05",
                            "email": "goremo05@gmail.com",
                            "password": "yrhuiak",
                            "consumerGuid": "B0B3DA99-1859-A499-90F6-1E3F69575DCD" // all clients must have consumer guid which pegs them to a given company
                        }
                    }
                ],
                "token": ""
            },
            "args": {}
        }
                
                
        /////////////////////////////////////////////////////////////////////////////////////////
        // 2. update password
        /////////////////////////////////////////////////////////////////////////////////////////
        There are circumstances that will require old password but in cases of 'forgotPassword',
        some token can be sent to user securely process update without use of 'oldPassword'
        {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "UpdatePassword",
            "dat": {
                "f_vals": [
                    {
                        "forgotPassword":false,
                        "oldPassword": "yrhuiak",
                        "query": {
                            "update": {
                                "password": "emj8a#jul"
                            },
                            "where": {
                                "userId": 1500
                            }
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": {}
        }

        // see use case for 'forgotPassword'
        {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "UpdatePassword",
            "dat": {
                "f_vals": [
                    {
                        "forgotPassword": true, // optional: used securely when oldPassword is not avialble (developer option...NOT end user) 
                        "oldPassword": null, // can be set to oldPassword text or set to null by develper to use in case of forgotPassword === true;
                        "query": {
                            "update": {
                                "password": "iiii"
                            },
                            "where": {
                                "userId": 1003
                            }
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": {}
        }
     * @param req 
     * @param res 
     */
    async UpdatePassword(req: Request, res: Response) {
        console.log('UserController::UpdatePassword()/01');
        try {
            console.log('UserController::UpdatePassword()/02');
            await this.svUser.updatePassword(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:UpdatePassword');
        }
    }

    /**
     * {
            "ctx": "Sys",
            "m": "Moduleman",
            "c": "User",
            "a": "GetCount",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "where": {"consumer-resourceId": 45763}
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": null
        }
     * @param req
     * @param res
     */
    async Delete(req: Request, res: Response) {
        try {
            await this.svUser.delete(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:Update');
        }
    }


    /**
     * {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "PugeUser",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "where": {"userGuid":"abcd"}
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": null
        }
     * @param req 
     * @param res 
     */
    async PugeUser(req: Request, res: Response) {
        try {
            await this.svUser.purgeUser(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController:Update');
        }
    }



    /**
     * {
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
                                "path": [
                                    "fieldPermissions",
                                    "userPermissions",
                                    [
                                        "userName"
                                    ]
                                ],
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
                                "path": [
                                    "fieldPermissions",
                                    "groupPermissions",
                                    [
                                        "userName"
                                    ]
                                ],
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
     * @param req 
     * @param res 
     */
    //  * @param req
    //  * @param res
    //  */
    async UpdateUserProfile(req: Request, res: Response) {
        console.log('UserController::UpdateUserProfile()/01');
        try {
            console.log('UserController::UpdateUserProfile()/02');
            await this.svUser.updateUserProfile(req, res);
        } catch (e: any) {
            await this.b.serviceErr(req, res, e, 'UserController::UpdateUserProfile');
        }
    }
}
```

```ts
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  Generated,
  BeforeInsert,
  BeforeUpdate,
  IsNull,
  Not,
  UpdateDateColumn,
  OneToMany,
  ObjectLiteral,
} from "typeorm";
import * as bcrypt from "bcrypt";
import { v4 as uuidv4 } from "uuid";
import moment from "moment";
import {
  validate,
  validateOrReject,
  Contains,
  IsInt,
  Length,
  IsEmail,
  IsFQDN,
  IsDate,
  Min,
  Max,
  IsJSON,
} from "class-validator";
import { CdModel, IsUnique } from "../../base/decorators/validators";
import { UniqueOnDatabase } from "../../base/decorators/UniqueValidation";
import { BaseService } from "../../base/base.service.js";
import { DocModel } from "../../moduleman/models/doc.model.js";
import { env } from "process";
import config from "../../../../config.js";
import { IShellConfig } from "../../base/i-base.js";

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

```ts
import { createConnection, getConnection } from "typeorm";
import "reflect-metadata";
import { cloneDeep } from "lodash";

// import { defer, from, interval, Observable, of, mergeMap, pipe, combineLatest } from 'rxjs';
import * as Rx from "rxjs";
import { BaseService } from "../../base/base.service.js";
import {
  UserModel,
  IUserProfile,
  userProfileDefault,
} from "../models/user.model.js";
import { NotificationTemplate } from "../models/registerNotifTemplate";
import { CdService } from "../../base/cd.service.js";
import { MailService } from "../../comm/services/mail.service.js";
import userConfig from "../userConfig";
import { Database } from "../../base/connect";
import * as bcrypt from "bcrypt";
import { DocModel } from "../../moduleman/models/doc.model.js";
import {
  IServiceInput,
  Fn,
  IRespInfo,
  IExtServiceInput,
  IQuery,
  ICdRequest,
  ISessionDataExt,
} from "../../base/i-base.js";
import { SessionService } from "./session.service.js";
import { SessionModel } from "../models/session.model.js";
import { ISessResp } from "../../base/i-base.js";
import { ModuleService } from "../../moduleman/services/module.service.js";
import { ConsumerService } from "../../moduleman/services/consumer.service.js";
import { UserViewModel } from "../models/user-view.model.js";
import { GroupService } from "./group.service.js";
import { GroupModel } from "../models/group.model.ts";
import { Logging } from "../../base/winston.log.js";
import config from "../../../../config.js";
import { ProfileServiceHelper } from "../../utils/profile-service-helper.js";
import { CdObjService } from "../../moduleman/services/cd-obj.service.js";
import { CdObjModel } from "../../moduleman/models/cd-obj.model.js";
import { ConsumerResourceService } from "../../moduleman/services/consumer-resource.service.js";
import { ConsumerResourceModel } from "../../moduleman/models/consumer-resource.model.js";
import { GroupMemberService } from "./group-member.service.js";
import { GroupMemberModel } from "../models/group-member.model.js";
import { truncate } from "fs/promises";
import { safeStringify } from "../../utils/safe-stringify.js";
import { ConsumerModel } from "../../moduleman/models/consumer.model.js";

export class UserService extends CdService {
  logger: Logging;
  cdToken: string;
  b: BaseService;
  userModel;
  mail: MailService;
  db;
  srvSess: SessionService;
  svModule: ModuleService;
  svConsumer: ConsumerService;
  requestPswd: string;
  plData: any;

  // i: IRespInfo = {
  //     messages: null,
  //     code: '',
  //     app_msg: ''
  // };

  loginState = false;

  /*
   * create rules
   */
  cRules: any = {
    required: ["userName", "email", "password"],
    noDuplicate: ["userName", "email"],
  };

  constructor() {
    super();
    this.logger = new Logging();
    this.b = new BaseService();
    this.mail = new MailService();
    this.userModel = new UserModel();
    this.srvSess = new SessionService();
    this.svModule = new ModuleService();
    this.svConsumer = new ConsumerService();
  }

  // async init() {
  //     if (!this.db) {
  //         const db = await new Database();
  //         await db.setConnEntity(UserModel);
  //         await db.setConnEntity(DocModel);
  //         await db.getConnection();
  //     }
  // }

  async create(req: Request, res: Response): Promise<void> {
    if (await this.validateCreate(req, res)) {
      const user = new UserModel();
      await this.beforeCreate(req, res);
      const serviceInput = {
        serviceInstance: this,
        serviceModel: UserModel,
        serviceModelInstance: user,
        docName: "Register User",
        dSource: 1,
      };
      const newUser: UserModel = await this.b.create(req, res, serviceInput);
      this.logger.logDebug(`UserService::create()/newUser:${newUser}`);
      const plData = this.b.getPlData(req);
      this.logger.logDebug("UserService::create()/plData:", plData);
      const retAfterCreate = await this.afterCreate(req, res, newUser);
      this.logger.logDebug(`retAfterCreate: ${JSON.stringify(retAfterCreate)}`);
      delete newUser.password; // do not return password field even though it is hashed
      this.b.cdResp.data = await newUser;
      this.b.cdResp.app_state.success = true;
      const r = await this.b.respond(req, res);
    } else {
      const i = {
        messages: this.b.err,
        code: "UserService:create",
        app_msg: "",
      };
      await this.b.setAppState(false, i, null);
      const r = await this.b.respond(req, res);
    }
  }

  async createI(
    req,
    res,
    serviceInputExt: IExtServiceInput<any>
  ): Promise<UserModel | boolean> {
    serviceInputExt.entityData.userGuid = this.b.getGuid();
    return await this.b.createI(req, res, serviceInputExt);
  }

  async beforeCreate(req: Request, res: Response) {
    this.b.setPlData(req, { key: "userGuid", value: this.b.getGuid() });
    this.b.setPlData(req, { key: "userEnabled", value: 1 });
    this.b.setPlData(req, { key: "activationKey", value: this.b.getGuid() });
    this.userModel.user_guid = this.b.getGuid();
    this.userModel.activation_key = this.b.getGuid();
    await this.cryptPassword(req);
  }

  async cryptPassword(req) {
    const d = await this.b.getPlData(req);
    this.requestPswd = this.plData.password;
    this.plData.password = await bcrypt.hash(d.password, 10);
  }

  async validateCreate(req: Request, res: Response) {
    this.logger.logDebug("UserService::validateCreate()/01");
    const svConsumer = new ConsumerService();
    const params = {
      controllerInstance: this,
      model: UserModel,
    };
    this.plData = this.b.getPlData(req);
    if (await this.b.validateUnique(req, res, params)) {
      this.logger.logDebug("UserService::validateCreate()/01");
      if (await this.b.validateRequired(req, res, this.cRules)) {
        this.logger.logDebug("UserService::validateCreate()/02");
        if (!svConsumer.getConsumerGuid(req)) {
          this.logger.logDebug("UserService::validateCreate()/03");
          this.b.err.push(
            "valid consumer token is missing in the auth request"
          );
          return false;
        } else {
          this.logger.logDebug("UserService::validateCreate()/04");
          const plData = await this.b.getPlData(req);
          if (
            (await this.svConsumer.consumerGuidIsValid(
              req,
              res,
              plData.consumerGuid
            )) === false
          ) {
            this.logger.logDebug("UserService::validateCreate()/05");
            this.b.err.push("consumer token is not valid");
            return false;
          }
          this.logger.logDebug("UserService::validateCreate()/06");
        }
        this.logger.logDebug("UserService::validateCreate()/07");
        return true;
      } else {
        this.b.err.push(
          `you must provide ${JSON.stringify(this.cRules.required)}`
        );
        return false;
      }
    } else {
      this.b.err.push(
        `duplication of ${JSON.stringify(this.cRules.noDuplicate)} not allowed`
      );
      return false;
    }
  }

  async afterCreate(req, res, userData: UserModel) {
    const sessData: SessionModel = await this.authI(req, res);
    this.b.sess = [sessData];
    this.logger.logDebug("UserService::afterCreate()/sessData:", sessData);
    // update req with token
    (req as any).post.dat.token = sessData.cdToken;
    const svGroup = new GroupService();
    svGroup.b = this.b;
    // every user must have 'pals' group after registration
    const palGroup = await svGroup.createPalsGroup(req, res, userData);
    this.logger.logDebug("UserService::afterCreate()/palGroup:", {
      palGroup: palGroup,
    });
    return await this.regisrationNotification(req, res, userData);
  }

  async regisrationNotification(req, res, newUser) {
    this.logger.logDebug("starting UserService::regisrationNotification()");
    if (userConfig.register.notification.email) {
      this.logger.logDebug("UserService::regisrationNotification()/newUser:", {
        u: newUser,
      });
      const nt = new NotificationTemplate();
      this.plData.msg = await nt.registerNotifTemplate(req, res, newUser);
      const mailRet = await this.mail.sendEmailNotif(
        await req,
        res,
        this.plData.msg,
        newUser
      );
      this.logger.logDebug(`mailRet: ${JSON.stringify(mailRet)}`);
    }
  }

  async activateUser(req: Request, res: Response, q?: IQuery) {
    try {
      this.logger.logDebug("UserService::activateUser()/01");
      if (!q) {
        q = this.b.getQuery(req);
        this.logger.logDebug("UserService::activateUser()/02");
        this.logger.logDebug(
          `UserService::activateUser()/q:${JSON.stringify(q)}`
        );
      }
      const qUser: IQuery = q;
      this.logger.logDebug("UserService::activateUser()/qUser:", qUser);
      if (await this.validateActivateUser(req, res, qUser)) {
        this.logger.logDebug("UserService::activateUser()/03");
        this.logger.logDebug("UserService::activateUser()/validation passed:");
        /**
         * update the user to active state
         */
        const qUpdateUser = {
          update: {
            userEnabled: true,
          },
          where: qUser.where,
        };
        const serviceInput = {
          serviceModel: UserModel,
          docName: "Activate User",
          cmd: {
            action: "update",
            query: qUpdateUser,
          },
          dSource: 1,
        };
        this.logger.logDebug("UserService::activateUser()/04");
        this.logger.logDebug(
          `UserService::activateUser()/serviceInput:${JSON.stringify(
            serviceInput
          )}`
        );
        const retUpdate = await this.updateI(req, res, serviceInput);
        this.logger.logDebug("UserService::activateUser()/05");
        this.logger.logDebug(
          "UserService::activateUser()/retUpdate:",
          retUpdate
        );
        /**
         * if update of records is succesfull, get user data'
         */
        if (retUpdate.affected > 0) {
          this.logger.logDebug("UserService::activateUser()/06");
          // construct service input
          const siUser = this.b.siGet(
            qUser,
            "UserService:activateUser",
            UserModel
          );
          this.logger.logDebug("UserService::activateUser()/07");
          this.logger.logDebug(
            `UserService::activateUser()/siUser:${JSON.stringify(siUser)}`
          );
          // get user data data
          const userData: UserModel[] = await this.read(req, res, siUser);
          this.logger.logDebug("UserService::activateUser()/08");
          this.logger.logDebug(
            "UserService::activateUser()/userData:",
            userData
          );
          /**
           * create a valid session for the user
           */
          const svSess = new SessionService();
          // get consumer payload
          const pl: ConsumerModel = this.b.getPlData(req, "consumer");
          this.logger.logDebug("UserService::activateUser()/pl:", pl);
          this.logger.logDebug("UserService::activateUser()/pl.consumerGuid:", {
            consumerGuid: pl.consumerGuid,
          });
          svSess.sessData.consumerGuid = pl.consumerGuid;
          (req as any).post.dat.f_vals[0].data = { consumerGuid: pl.consumerGuid };
          const sessData = await svSess.create(req, res, userData[0]);
          (req as any).post.dat.token = sessData.cdToken;
          /**
           * Todo:
           * - if pl.consumerGuid is not available or invalid, abort and respond
           */

          // if(!pl.consumerGuid){
          //   return;
          // }

          /**
           * Post activation process:
           * - create a corresponding user as cdObj
           *
           */

          const svCdObj = new CdObjService();
          const sessionDataExt: ISessionDataExt =
            await svSess.getSessionDataExt(req, res, true);
          this.logger.logDebug("UserService::activateUser()/09");
          this.logger.logDebug(
            `UserService::activateUser()/sessionDataExt:${JSON.stringify(
              sessionDataExt
            )}`
          );
          /**
           * Create corresponding cd-obj of the activated user
           */
          const cdObjData: CdObjModel = {
            cdObjName: userData[0].userGuid,
            objGuid: userData[0].userGuid,
            cdObjTypeGuid: "a237cc2b-e895-4596-a963-9b6e74d0f7b2", // user
            parentModuleGuid: "00e7c6a8-83e4-40e2-bd27-51fcff9ce63b", // user module
          };
          this.logger.logDebug(
            `UserService::purgeUser()/cdObjData:${JSON.stringify(cdObjData)}`
          );
          const si = {
            serviceInstance: svCdObj,
            serviceModel: CdObjModel,
            serviceModelInstance: svCdObj.serviceModel,
            docName: "CdObjService::CreateI",
            dSource: 1,
          };
          // this.logger.logDebug(`UserService::purgeUser()/si:${JSON.stringify(si)}`);
          const serviceInputExt: IExtServiceInput<any> = {
            serviceInput: si,
            entityData: cdObjData,
          };
          // this.logger.logDebug(`UserService::purgeUser()/serviceInputExt:${JSON.stringify(IExtServiceInput<any>)}`);
          let respCreateCdObj: CdObjModel = (await svCdObj.createI(
            req,
            res,
            serviceInputExt
          )) as CdObjModel;
          this.logger.logDebug("UserService::activateUser()/10");
          this.logger.logDebug("UserService::activateUser()/respCreateCdObj:", {
            resp: respCreateCdObj,
          });

          // /**
          //  * get cdObj guid
          //  */
          /*
           * - create a corresponding consumerResource (user) for session consumer
           *
           */
          // this.logger.logDebug("UserService::activateUser()/respGetCdObj.cdObjGuid:", {cdObjGuid: respGetCdObj.cdObjGuid,});
          const svConsumerResource = new ConsumerResourceService();
          const consumerResourceData: ConsumerResourceModel = {
            cdObjTypeGuid: "a237cc2b-e895-4596-a963-9b6e74d0f7b2", // user
            consumerGuid: sessionDataExt.currentConsumer.consumerGuid, // consumer by session
            consumerId: sessionDataExt.currentConsumer.consumerId,
            cdObjGuid: respCreateCdObj.cdObjGuid, // cdObjGuid of the just created cdObj above
            cdObjId: respCreateCdObj.cdObjId,
            consumerResourceTypeId: 6, // consumer user
            consumerResourceName: userData[0].userGuid,
            objId: userData[0].userId,
            consumerResourceEnabled: true,
          };
          this.logger.logDebug(
            `UserService::activateUser()/consumerResourceData:${JSON.stringify(
              consumerResourceData
            )}`
          );
          const siConsRes = {
            serviceInstance: svConsumerResource,
            serviceModel: ConsumerResourceModel,
            serviceModelInstance: svConsumerResource.serviceModel,
            docName: "CdObjService::activateUser",
            dSource: 1,
          };
          const serviceInputExtConsRes: IExtServiceInput<any> = {
            serviceInput: siConsRes,
            entityData: consumerResourceData,
          };
          // this.logger.logDebug(
          //   `UserService::activateUser()/serviceInputExtConsRes:${JSON.stringify(
          //     serviceInputExtConsRes
          //   )}`
          // );
          this.logger.logDebug("UserService::activateUser()/13");
          let respCreateConsRes = await svConsumerResource.createI(
            req,
            res,
            serviceInputExtConsRes
          );
          this.logger.logDebug("UserService::activateUser()/14");
          this.logger.logDebug(
            "UserService::activateUser()/respCreateConsRes:",
            { resp: respCreateConsRes }
          );
          this.logger.logDebug("UserService::activateUser()/14-1");
          /*
           * - join personal group member
           * - Note: all consumers should have the module 'personal' as a resource
           */
          const svGroupMember = new GroupMemberService();
          const groupData: GroupMemberModel = {
            groupMemberGuid: this.b.getGuid(),
            userIdMember: userData[0].userId,
            memberGuid: userData[0].userGuid,
            groupGuidParent: "d5270988-cb1a-427b-977f-4a78e709fda9", // guid for 'personal' group
            cdObjTypeId: 9, // user
            groupMemberEnabled: true,
          };
          this.logger.logDebug(
            `UserService::purgeUser()/groupData:${JSON.stringify(groupData)}`
          );
          this.logger.logDebug("UserService::activateUser()/14-2");
          const siGroupMember = {
            serviceInstance: svGroupMember,
            serviceModel: GroupMemberModel,
            serviceModelInstance: svGroupMember.serviceModel,
            docName: "CdObjService::activateUser",
            dSource: 1,
          };
          this.logger.logDebug("UserService::activateUser()/14-3");
          const serviceInputExtGroupMember: IExtServiceInput<any> = {
            serviceInput: siGroupMember,
            entityData: groupData,
          };
          // this.logger.logDebug(
          //   `UserService::activateUser()/serviceInputExtGroupMember:${JSON.stringify(
          //     serviceInputExtGroupMember
          //   )}`
          // );
          this.logger.logDebug("UserService::activateUser()/14-4");
          this.logger.logDebug("UserService::activateUser()/15");
          let respCreateGroupMember = await this.createI(
            req,
            res,
            serviceInputExtGroupMember
          );
          this.logger.logDebug("UserService::activateUser()/16");
          this.logger.logDebug(
            "UserService::activateUser()/respCreateGroupMember:",
            { resp: respCreateGroupMember }
          );
          this.b.cdResp.data = userData;
          this.b.cdResp.app_state.success = true;
          this.b.i.app_msg = `Your account is activated!`;
          const r = await this.b.respond(req, res);
        } else {
          const i = {
            messages: this.b.err,
            code: "UserService:create",
            app_msg: "There was an error activating your account",
          };
          await this.b.setAppState(false, i, null);
          const r = await this.b.respond(req, res);
        }
      } else {
        /**
         * respond with invalid key message
         */
        const i = {
          messages: this.b.err,
          code: "UserService:create",
          app_msg: "The key provided is invalid",
        };
        await this.b.setAppState(false, i, null);
        const r = await this.b.respond(req, res);
      }
    } catch (e: any) {
      /**
       * respond with server error message
       */
      this.b.err.push((e as Error).message);
      const i = {
        messages: this.b.err,
        code: "UserService:create",
        app_msg: "There was an error activating your account",
      };
      await this.b.setAppState(false, i, null);
      const r = await this.b.respond(req, res);
    }
  }


  async validateActivateUser(req: Request, res: Response, q: IQuery): Promise<boolean> {
    this.logger.logDebug("UserService::validateActivateUser()/01");
    this.logger.logDebug(
      `UserService::validateActivateUser()/q: ${JSON.stringify(q)}`
    );
    let ret = false;

    if (!("where" in q)) {
      this.logger.logDebug("UserService::validateActivateUser()/02");
      this.logger.logDebug("UserService::validateActivateUser()/q:", q);
      return false;
    }

    if (!("activationKey" in q.where)) {
      this.logger.logDebug("UserService::validateActivateUser()/03");
      this.logger.logDebug("UserService::validateActivateUser()/q:", q);
      return false;
    }

    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService:validateActivationKey",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    const userData = await this.read(req, res, serviceInput);
    this.logger.logDebug("UserService::validateActivateUser()/04");
    this.logger.logDebug(
      "UserService::validaUserServUserService::activateUser()/04ice::activateUser()/serviceInput:UserServUserService::activateUser()/04ice::activateUser()/serviceInput:teActivationKey()/userData:",
      userData
    );
    // const userData: UserModel[] = await this.read(req, res, q);
    this.logger.logDebug(
      `UserService::validateActivationKey()/userData:${JSON.stringify(
        userData
      )}`
    );
    if (userData.length > 0) {
      this.logger.logDebug("UserService::validatePurgeUser()/05");
      ret = true;
    } else {
      this.logger.logDebug("UserService::validatePurgeUser()/06");
      ret = false;
    }
    return ret;
  }

  async createMulti(req: Request, res: Response): Promise<void> {
    createConnection()
      .then(async (connection) => {
        const d = this.plData;
        const regResp = await getConnection()
          .createQueryBuilder()
          .insert()
          .into(UserModel)
          .values(
            d
            // [
            //     { fname: 'Timber', lname: 'Saw', password: 'secret', email: 'eee', username: 'tisaw' },
            //     { fname: 'Phantom', lname: 'Lancer', password: 'admin', email: 'fff', username: 'phalance' }
            // ]
          )
          .execute();
        getConnection().close();
        const r = await this.b.respond(req, res);
      })
      .catch(async (error) => {
        getConnection().close();
        this.logger.logDebug(`Error: ${error}`);
        // return error;
        await this.b.respond(req, res);
      });
  }

  async createDoc(req, res, savedUser) {
    const doc = new DocModel();
    const userRepository = await getConnection().getRepository(UserModel);
    doc.docName = "Register User";
    return await userRepository.save(await this.b.getPlData(req));
  }

  async getUserActiveCo() {
    return {};
  }

  async getContacts(cuid) {
    return [{}];
  }

  // async getUserProfileI(req: Request, res: Response) {
  //     const svSess = new SessionService()
  //     const sessionDataExt: ISessionDataExt = await svSess.getSessionDataExt(req, res)

  //     const serviceInput: IServiceInput<any> = {
  //         serviceModel: UserModel,
  //         docName: 'UserService::getUser$',
  //         cmd: {
  //             action: 'find',
  //             query: { where: (req as any).post.dat.f_vals[0] }
  //         },
  //         dSource: 1
  //     }
  //     return await this.read(req, res, serviceInput)
  // }

  /**
   * Use BaseService for simple search
   * @param req
   * @param res
   */
  async read(req: Request, res: Response, serviceInput: IServiceInput<any>): Promise<any> {
    return await this.b.read(req, res, serviceInput);
  }

  async update(req: Request, res: Response) {
    // this.logger.logDebug('UserService::update()/01');
    let q = this.b.getQuery(req);
    q = this.beforeUpdate(q);
    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService::update",
      cmd: {
        action: "update",
        query: q,
      },
      dSource: 1,
    };
    // this.logger.logDebug('UserService::update()/02')
    this.b.update$(req, res, serviceInput).subscribe((ret: any) => {
      this.b.cdResp.data = ret;
      this.b.respond(req, res);
    });
  }

  async updateI(req: Request, res: Response, serviceInput: IServiceInput<any>) {
    return await this.b.update(req, res, serviceInput);
  }

  /**
   * harmonise any data that can
   * result in type error;
   * @param q
   * @returns
   */
  beforeUpdate(q: any) {
    if (q.update.userEnabled === "") {
      q.update.userEnabled = null;
    }
    return q;
  }

  /**
     * {
            "ctx": "Sys",
            "m": "User",
            "c": "User",
            "a": "UpdatePassword",
            "dat": {
                "f_vals": [
                    {
                        "forgotPassword": true, // optional: used securely when oldPassword is not avialble (developer option...NOT end user) 
                        "oldPassword": null, // can be set to oldPassword text or set to null by develper to use in case of forgotPassword === true;
                        "query": {
                            "update": {
                                "password": "iiii"
                            },
                            "where": {
                                "userId": 1003
                            }
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": {}
        }
     * @param req 
     * @param res 
     */
  async updatePassword(req: Request, res: Response) {
    // this.logger.logDebug('UserService::update()/01');
    await this.beforeUpdatePassword(req, res, this.b.getQuery(req));
    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService::update",
      cmd: {
        action: "update",
        query: this.b.getQuery(req),
      },
      dSource: 1,
    };
    this.logger.logDebug("UserService::update()/02");
    this.logger.logDebug("UserService::update()/serviceInput:", serviceInput);
    this.b.update$(req, res, serviceInput).subscribe((ret: any) => {
      this.b.cdResp.data = ret;
      this.b.respond(req, res);
    });
  }

  async beforeUpdatePassword(req: Request, res: Response, q: IQuery) {
    this.plData = this.b.getPlData(req);
    // 1. get cUser
    this.logger.logDebug("UserService::beforeUpdatePassword()/q:", q);
    this.requestPswd = (req as any).post.dat.f_vals[0].oldPassword;
    this.logger.logDebug(
      "UserService::beforeUpdatePassword()/this.requestPswd:",
      { requestPswd: this.requestPswd }
    );
    // 1. confirm old password
    const qExists = { where: { userId: q.where.userId } };
    const cUser = await this.getUserI(req, res, qExists);
    this.logger.logDebug("UserService::beforeUpdatePassword()/cUser:", cUser);
    if (cUser.length > 0) {
      if (await this.verifyPassword(req, res, cUser)) {
        // old password is valid
        this.logger.logDebug(
          "UserService::beforeUpdatePassword()/(req as any).post.dat.f_vals[0].update.password 1:",
          (req as any).post.dat.f_vals[0].query.update.password
        );
        // 2. bicrypt the new password
        (req as any).post.dat.f_vals[0].query.update.password = await bcrypt.hash(
          (req as any).post.dat.f_vals[0].query.update.password,
          10
        );
        this.logger.logDebug(
          "UserService::beforeUpdatePassword()/(req as any).post.dat.f_vals[0].update.password 2:",
          (req as any).post.dat.f_vals[0].query.update.password
        );
      } else {
        const i = {
          messages: this.b.err,
          code: "UserService:beforeUpdatePassword",
          app_msg: "incorrect old-password",
        };
        await this.b.setAppState(false, i, null);
        const r = await this.b.respond(req, res);
      }
      // return q;
    } else {
      const i = {
        messages: this.b.err,
        code: "UserService:beforeUpdatePassword",
        app_msg: "user not found",
      };
      await this.b.setAppState(false, i, null);
      const r = await this.b.respond(req, res);
    }
  }

  async getUserI(req: Request, res: Response, q?: IQuery): Promise<UserModel[]> {
    if (q == null) {
      q = this.b.getQuery(req);
    }
    this.logger.logDebug("UserService::getUserI/q:", q);
    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService::getUserI",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    try {
      return this.b.read(req, res, serviceInput);
    } catch (e: any) {
      this.logger.logDebug("UserService::getUserI()/e:", e);
      this.b.err.push(e.toString());
      const i = {
        messages: this.b.err,
        code: "UserService:getUserI",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }

  async getI(req: Request, res: Response, q?: IQuery): Promise<UserModel[]> {
    if (q == null) {
      q = this.b.getQuery(req);
    }
    this.logger.logDebug("UserService::getI/q:", q);
    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService::getI",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    try {
      return this.b.read(req, res, serviceInput);
    } catch (e: any) {
      this.logger.logDebug("UserService::getI()/e:", e);
      this.b.err.push(e.toString());
      const i = {
        messages: this.b.err,
        code: "UserService:getI",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }

  remove(req: Request, res: Response): Promise<void> {
    this.logger.logDebug(`starting SessionService::remove()`);
    return null;
  }

  rbCreate(): number {
    return 1;
  }

  rbUpdate(): number {
    return 1;
  }

  rbRemove(): number {
    return 1;
  }

  async auth(req: Request, res: Response) {
    this.logger.logDebug("UserService::auth()/01");
    const svSess = new SessionService();
    this.logger.logDebug("auth()/UserModel:", {
      userModel: JSON.stringify(UserModel),
    });
    this.logger.logDebug("auth()/(req as any).post:", {
      dat: JSON.stringify((req as any).post.dat),
    });
    this.plData = this.b.getPlData(req);
    const q: IQuery = {
      /**
       * get requested user and 'anon' data/ anon data is used in case of failure
       * anon data is in readiness for failed or invalid login process
       * In other words 'anon' for anonimous user is also a valid user but with
       * limited privileges
       */
      where: [{ userName: this.plData.userName }, { userName: "anon" }],
    };
    const serviceInput: IServiceInput<any> = {
      serviceModel: UserModel,
      modelName: "UserModel",
      docName: "UserService::get",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    const result: UserModel[] = await this.b.get(req, res, serviceInput);
    this.logger.logDebug("UserService::auth()/result:", result);
    const guest = await this.resolveGuest(req, res, result);
    this.logger.logDebug("UserService::auth()/guest:", guest);
    try {
      this.logger.logDebug("UserService::auth()/02");
      await this.authResponse(req, res, guest);
    } catch (e: any) {
      this.logger.logDebug("UserService::auth()/03");
      this.b.i.app_msg = `oops! there was an error fetching response`;
      this.b.err.push(this.b.i.app_msg);
      this.b.setAppState(false, this.b.i, svSess.sessResp);
      this.b.respond(req, res);
    }
  }

  async resolveGuest(req, res, guestArr: UserModel[]): Promise<UserModel> {
    this.logger.logDebug("UserService::resolveGuest()/01");
    const plData = this.b.getPlData(req);
    this.logger.logDebug("UserService::resolveGuest()/plData:", plData);
    if (guestArr.length > 0) {
      this.logger.logDebug("UserService::resolveGuest()/02");
      // search if given username exists
      this.logger.logDebug(
        "UserService::resolveGuest()/this.plData:",
        this.plData
      );
      let cUser: UserModel[] = guestArr.filter(
        (u) => u.userName === this.plData.userName
      );
      this.logger.logDebug("UserService::resolveGuest()/cUser:", cUser);
      if (cUser.length > 0) {
        this.logger.logDebug("UserService::resolveGuest()/03");
        this.requestPswd = this.plData.password;
        // if exists, check password
        // ...check password
        if (await this.verifyPassword(req, res, cUser)) {
          /**
           * handle if password is valid but the user is disabled...
           */
          if (!cUser[0].userEnabled) {
            this.logger.logDebug("UserService::resolveGuest()/040");
            this.b.i.app_msg =
              "You are attempting to access an inactive account";
            cUser = guestArr.filter((u) => u.userName === "anon");
            return cUser[0];
          }

          /**
           * handle successful login
           */
          this.logger.logDebug("UserService::resolveGuest()/031");
          // if password is ok, return user data
          this.loginState = true;
          this.b.i.app_msg = `Welcome ${cUser[0].userName}!`;
          return cUser[0];
        } else {
          this.logger.logDebug("UserService::resolveGuest()/040");
          // else if password is invialid, select anon user and return
          this.b.i.app_msg = "Login failed!";
          cUser = guestArr.filter((u) => u.userName === "anon");
          return cUser[0];
        }
      } else {
        this.logger.logDebug("UserService::resolveGuest()/04");
        // else if user name does not exists, seach for anon user and return
        this.b.i.app_msg = "Login failed!";
        cUser = guestArr.filter((u) => u.userName === "anon");
        return cUser[0];
      }
    }
  }

  async verifyPassword(req, res, cUser: UserModel[]) {
    this.logger.logDebug("UserService::verifyPassword()/01");
    // const plData = await this.b.getPlData(req);
    // this.logger.logDebug('UserService::verifyPassword()/plData:', plData)
    this.logger.logDebug("UserService::verifyPassword()/cUser:", cUser);
    // this.logger.logDebug('UserService::verifyPassword()/plData.password:', plData.password)
    this.logger.logDebug("UserService::verifyPassword()/cUser.password:", {
      pswd: cUser[0].password,
    });
    this.logger.logDebug("UserService::verifyPassword()/this.requestPswd:", {
      requestPswd: this.requestPswd,
    });
    let validPassword: any = null;
    if ((req as any).post.dat.f_vals[0].forgotPassword) {
      // overide verification in circumstances where password is forgotten
      validPassword = true;
    } else {
      validPassword = await bcrypt.compare(this.requestPswd, cUser[0].password);
    }

    this.logger.logDebug("UserService::verifyPassword()/02");
    this.logger.logDebug(
      "UserService::verifyPassword()/validPassword:",
      validPassword
    );
    if (validPassword) {
      this.logger.logDebug("UserService::verifyPassword()/03");
      return true;
    } else {
      this.logger.logDebug("UserService::verifyPassword()/04");
      return false;
    }
  }

  /**
   * Auth internal
   * used when not relying on request data but internal process
   * @param req
   * @param res
   */
  async authI(req: Request, res: Response): Promise<SessionModel> {
    // const svSess = new SessionService();
    this.logger.logDebug("auth()/(req as any).post:", { dat: (req as any).post.dat });
    const q: IQuery = {
      // get requested user and 'anon' data/ anon data is used in case of failure
      where: [{ userName: this.plData.userName }, { userName: "anon" }],
    };
    const serviceInput: IServiceInput<any> = {
      serviceModel: UserModel,
      modelName: "UserModel",
      docName: "UserService::get",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    const result: UserModel[] = await this.b.get(req, res, serviceInput);
    const guest = await this.resolveGuest(req, res, result);
    this.logger.logDebug("UserService::auth1()/guest:", guest);
    return await this.srvSess.create(req, res, guest);
  }

  async authResponse(req, res, guest: UserModel) {
    this.logger.logDebug("UserService::authResponse()/01");
    this.b.logTimeStamp("UserService::authResponse/01");
    // this.logger.logDebug('UserService::authResponse/01:');
    const svSession = new SessionService();
    const clientId = await svSession.getDeviceNetId(req);
    this.logger.logDebug(
      `UserService::authResponse/clientId:${JSON.stringify(clientId)}`
    );
    this.processResponse$(req, res, guest).subscribe((ret: any) => {
      this.logger.logDebug("UserService::authResponse()/02");
      this.b.logTimeStamp("ModuleService::authResponse/02/ret:");

      // this.logger.logDebug(`UserService::authResponse()/02/ret:${JSON.stringify(ret: any)}`, ret);
      // const i = null;
      const sessData: ISessResp = {
        cd_token: ret.sessResult.cdToken,
        userId: ret.modulesUserData.userData.userId,
        jwt: null,
        ttl: ret.sessResult.ttl,
        clientId: this.b.getClientId(clientId),
      };
      this.logger.logDebug(
        `UserService::authResponse/sessData:${JSON.stringify(sessData)}`
      );

      if (ret.modulesUserData.menuData.length > 0) {
        this.logger.logDebug("UserService::authResponse()/03");
        ret.modulesUserData.menuData = ret.modulesUserData.menuData.filter(
          (menu) => menu !== null
        );
      } else {
        this.logger.logDebug("UserService::authResponse()/04");
        this.b.i.app_msg = `Sorry, you must be a member of this company to access any resources`;
        this.loginState = false;
        ret.modulesUserData.menuData = [];
      }
      this.logger.logDebug("UserService::authResponse()/05");
      this.b.i.messages = this.b.err;
      this.b.setAppState(this.loginState, this.b.i, sessData);
      this.b.cdResp.data = ret.modulesUserData;
      this.b.respond(req, res);
    });
  }

  processResponse$(req, res, guest: UserModel): Rx.Observable<any> {
    this.b.logTimeStamp("UserService::processResponse$/01");
    delete guest.password;

    // Create an observable for session data
    const sessData$: Rx.Observable<SessionModel> = Rx.from(
      this.srvSess.create(req, res, guest)
    );

    // Now using mergeMap to ensure sessData$ is resolved before passing it to getModulesUserData$
    return sessData$.pipe(
      Rx.mergeMap((sessData) => {
        (req as any).post.dat.token = sessData.cdToken;
        // Call getModulesUserData$ with sessData instead of guest
        const modulesUserData$ = this.svModule.getModulesUserData$(
          req,
          res,
          sessData
        );

        // Use forkJoin to combine sessData and modulesUserData
        return Rx.forkJoin({
          sessResult: Rx.of(sessData), // Wrapping sessData into an observable
          modulesUserData: modulesUserData$,
        });
      }),
      Rx.defaultIfEmpty({
        sessResult: sessData$.pipe(Rx.mergeMap((r: any) => Rx.of(r: any))),
        modulesUserData: {
          consumer: [],
          menuData: [],
          userData: {},
        },
      })
    );
  }

  async getUserByID(req, res, uid) {
    const serviceInput = {
      serviceInstance: this,
      serviceModel: UserModel,
      docModel: DocModel,
      docName: "UserService::getUserByID",
      cmd: {
        action: "find",
        query: { where: { userId: uid } },
      },
      dSource: 1,
    };
    return await this.read(req, res, serviceInput);
  }

  validateLogin(req) {
    let isValid = true;
    if (!this.plData.consumer_guid) {
      isValid = false;
    }

    if (!this.plData.consumer_guid) {
      this.b.err.push("consumerGuid is missing or invalid");
      isValid = false;
    }
    return isValid;
  }

  async getUser(req: Request, res: Response, q?: IQuery) {
    if (q == null) {
      q = this.b.getQuery(req);
    }
    this.logger.logDebug("UserService::getUser/f:", q);
    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService::getUser$",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    try {
      this.b.read$(req, res, serviceInput).subscribe((r: any) => {
        this.logger.logDebug("UserService::read$()/r:", r);
        this.b.i.code = "UserController::Get";
        const svSess = new SessionService();
        svSess.sessResp.cd_token = (req as any).post.dat.token;
        svSess.sessResp.ttl = svSess.getTtl();
        this.b.setAppState(true, this.b.i, svSess.sessResp);
        this.b.cdResp.data = r;
        this.b.respond(req, res);
      });
    } catch (e: any) {
      this.logger.logDebug("UserService::read$()/e:", e);
      this.b.err.push(e.toString());
      const i = {
        messages: this.b.err,
        code: "BaseService:update",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }

  getUserCount(req: Request, res: Response) {
    const q = this.b.getQuery(req);
    this.logger.logDebug("UserService::getUserCount/q:", q);
    const serviceInput = {
      serviceModel: UserViewModel,
      docName: "UserService::getUserCount$",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    this.b.readCount$(req, res, serviceInput).subscribe((r: any) => {
      this.b.i.code = "UserController::Get";
      const svSess = new SessionService();
      svSess.sessResp.cd_token = (req as any).post.dat.token;
      svSess.sessResp.ttl = svSess.getTtl();
      this.b.setAppState(true, this.b.i, svSess.sessResp);
      this.b.cdResp.data = r;
      this.b.respond(req, res);
    });
  }


  getUserQB(req: Request, res: Response) {
    this.logger.logDebug("UserService::getUserQB()/1");
    this.b.entityAdapter.registerMappingFromEntity(UserViewModel);
    const q = this.b.getQuery(req);
    const serviceInput = {
      serviceModel: UserViewModel,
      docName: "UserService::getUserQB",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };

    this.b.readQB$(req, res, serviceInput).subscribe((r: any) => {
      this.b.i.code = serviceInput.docName;
      const svSess = new SessionService();
      svSess.sessResp.cd_token = (req as any).post.dat.token;
      svSess.sessResp.ttl = svSess.getTtl();
      this.b.setAppState(true, this.b.i, svSess.sessResp);
      this.b.cdResp.data = r;
      this.b.respond(req, res);
    });
  }


  delete(req: Request, res: Response) {
    const q = this.b.getQuery(req);
    this.logger.logDebug("UserService::delete()/q:", q);
    const serviceInput = {
      serviceModel: UserModel,
      docName: "UserService::delete",
      cmd: {
        action: "delete",
        query: q,
      },
      dSource: 1,
    };

    this.b.delete$(req, res, serviceInput).subscribe((ret: any) => {
      this.b.cdResp.data = ret;
      this.b.respond(req, res);
    });
  }

  /**
   * - remove corresponding user as cdObj
   * - remove corresponding consumerResource for session consumer
   * - remove membership from all groups
   * @param req
   * @param res
   */
  async purgeUser(req: Request, res: Response, q?: IQuery) {
    this.logger.logDebug("UserService::purgeUser()/01");
    if (!q) {
      q = this.b.getQuery(req);
      this.logger.logDebug("UserService::purgeUser()/02");
      this.logger.logDebug(`UserService::purgeUser()/pl:${JSON.stringify(q)}`);
    }

    this.logger.logDebug("UserService::purgeUser()/03");
    if (this.validatePurgeUser(req, res, q)) {
      this.logger.logDebug("UserService::purgeUser()/04");
      // let q: IQuery;
      if ("userId" in q.where) {
        this.logger.logDebug("UserService::purgeUser()/05");
        q = {
          where: {
            userId: q.where.userId,
          },
        };
      }
      this.logger.logDebug("UserService::purgeUser()/06");
      if ("userGuid" in q.where) {
        this.logger.logDebug("UserService::purgeUser()/07");
        q = {
          where: {
            userGuid: q.where.userGuid,
          },
        };
      }

      const serviceInput = {
        serviceModel: UserModel,
        docName: "UserService:Purge User",
        cmd: {
          action: "find",
          query: q,
        },
        dSource: 1,
      };
      this.logger.logDebug("UserService::purgeUser()/08");
      const userData = await this.read(req, res, serviceInput);
      this.logger.logDebug("UserService::purgeUser()/10");
      this.logger.logDebug("UserService::purgeUser()/userData:", userData);
      /**
       * if user data'
       */
      if (userData.length > 0) {
        /**
         * - remove corresponding user as cdObj
         */
        this.logger.logDebug("UserService::purgeUser()/11");
        const svCdObj = new CdObjService();
        const si = {
          serviceInstance: svCdObj,
          serviceModel: CdObjModel,
          serviceModelInstance: svCdObj.serviceModel,
          docName: "CdObjService::CreateI",
          cmd: {
            action: "find",
            query: { where: { objGuid: userData[0].userGuid } },
          },
          dSource: 1,
        };
        this.logger.logDebug("UserService::purgeUser()/12");
        let respDeleteCdObj = await this.b.delete(req, res, si);
        this.logger.logDebug("UserService::purgeUser()/respDeleteCdObj:", {
          resp: respDeleteCdObj,
        });

        /*
         * - delete corresponding consumerResource (user) for session consumer
         *
         */
        const svConsumerResource = new ConsumerResourceService();
        const siConsRes = {
          serviceInstance: svConsumerResource,
          serviceModel: ConsumerResourceModel,
          serviceModelInstance: svConsumerResource.serviceModel,
          docName: "CdObjService::purgeUser",
          cmd: {
            action: "delete",
            query: { where: { objGuid: userData[0].userGuid } },
          },
          dSource: 1,
        };
        this.logger.logDebug("UserService::purgeUser()/13");
        let respDeleteConsRes = await this.b.delete(req, res, siConsRes);
        this.logger.logDebug("UserService::purgeUser()/respDeleteConsRes:", {
          resp: respDeleteConsRes,
        });
        /*
         * - remove user from personal group
         */
        this.logger.logDebug("UserService::purgeUser()/14");
        const svGroupMember = new GroupMemberService();
        const siGroupMember = {
          serviceInstance: svGroupMember,
          serviceModel: GroupMemberModel,
          serviceModelInstance: svGroupMember.serviceModel,
          docName: "CdObjService::purgeUser",
          cmd: {
            action: "delete",
            query: { where: { memberGuid: userData[0].userGuid } },
          },
          dSource: 1,
        };
        this.logger.logDebug("UserService::purgeUser()/15");
        let respCreateGroupMember = await this.b.delete(
          req,
          res,
          siGroupMember
        );
        this.logger.logDebug(
          "UserService::purgeUser()/respCreateGroupMember:",
          {
            resp: respCreateGroupMember,
          }
        );
        this.logger.logDebug("UserService::purgeUser()/16");
        /**
         * remove user
         */
        const siUser = {
          serviceInstance: this,
          serviceModel: UserModel,
          serviceModelInstance: this.serviceModel,
          docName: "CdObjService::purgeUser",
          cmd: {
            action: "delete",
            query: { where: { userGuid: userData[0].userGuid } },
          },
          dSource: 1,
        };
        this.logger.logDebug("UserService::purgeUser()/17");
        let respUser = await this.b.delete(req, res, siUser);
        this.logger.logDebug("UserService::purgeUser()/respUser:", {
          resp: respUser,
        });
        this.logger.logDebug("UserService::purgeUser()/17");
        this.b.cdResp.data = userData;
        this.b.cdResp.app_state.success = true;
        this.b.i.app_msg = `user has been purged from the system!`;
        const r = await this.b.respond(req, res);
      } else {
        const i = {
          messages: this.b.err,
          code: "UserService:purgeUser",
          app_msg: "There was an error activating your account",
        };
        await this.b.setAppState(false, i, null);
        const r = await this.b.respond(req, res);
      }
    } else {
      const i = {
        messages: this.b.err,
        code: "UserService:purgeUser",
        app_msg: "There was a validation error in the data provided",
      };
      await this.b.setAppState(false, i, null);
      const r = await this.b.respond(req, res);
    }
  }

  validatePurgeUser(req: Request, res: Response, q: IQuery): boolean {
    this.logger.logDebug("UserService::validatePurgeUser()/01");
    this.logger.logDebug("UserService::validatePurgeUser()/q:", q);

    if (!q || !q.where) {
      this.logger.logDebug("UserService::validatePurgeUser()/02");
      return false;
    }

    const hasUserGuid = "userGuid" in q.where && q.where.userGuid;
    const hasUserId = "userId" in q.where && q.where.userId;

    if (!(hasUserGuid || hasUserId)) {
      this.logger.logDebug("UserService::validatePurgeUser()/03");
      return false;
    }

    this.logger.logDebug("UserService::validatePurgeUser()/04");
    return true;
  }

  /**
   * get anon user data
   */
  async getAnon(req: Request, res: Response) {
    const serviceInput: IServiceInput<any> = {
      serviceInstance: this,
      serviceModel: UserModel,
      docName: "UserService::getAnon",
      cmd: {
        action: "count",
        query: { where: { userName: "anon" } },
      },
      dSource: 1,
    };
    return await this.b.read(req, res, serviceInput);
  }

  //////////////////////////////////////////////////////////////////////////////////////////////////
  // STARTING USER PROFILE FEATURES
  // Public method to update user profile (e.g., avatar, bio)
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

  /////////////////////////////////////////////
  // NEW USER PROFILE METHODS...USING COMMON CLASS ProfileServiceHelper
  //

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

  async modifyProfile(existingData, profileConfig) {
    return await ProfileServiceHelper.modifyProfile(
      existingData,
      profileConfig
    );
  }

  async getUserProfile(req: Request, res: Response) {
    try {
      this.logger.logDebug("UserService::getUserProfile()/01");
      const pl = this.b.getPlData(req);
      const userId = pl.userId;

      // Retrieve the user profile using an internal method
      const profile = await this.getUserProfileI(req, res, userId);
      if (profile) {
        this.logger.logDebug("UserService::getUserProfile()/02");
        this.b.i.code = "UserService::getUserProfile";
        const svSess = new SessionService();
        svSess.sessResp.cd_token = (req as any).post.dat.token;
        svSess.sessResp.ttl = svSess.getTtl();
        await this.b.setAppState(true, this.b.i, svSess.sessResp);
        this.b.cdResp.data = profile;
        await this.b.respond(req, res);
      } else {
        this.logger.logDebug("UserService::getUserProfile()/03");
        const e = "the user provided is invalid";
        this.b.err.push(e);
        const i = {
          messages: this.b.err,
          code: "UserService:getProfile",
          app_msg: "",
        } as IRespInfo;
        this.b.serviceErr(req, res, e, i.code);
        this.b.respond(req, res);
      }
    } catch (e: any) {
      this.logger.logDebug("UserService::getUserProfile()/04");
      this.b.err.push(e.toString());
      const i = {
        messages: this.b.err,
        code: "UserService:getProfile",
        app_msg: "",
      };
      this.b.serviceErr(req, res, e, i.code);
      this.b.respond(req, res);
    }
  }

  // Public method to get a user profile
  async getCurrentUserProfile(req: Request, res: Response) {
    try {
      const svSession = new SessionService();
      const session = await svSession.getSession(req, res);
      const userId = session[0].currentUserId;
      this.logger.logDebug(
        `UserServices::getCurrentUserProfile9)/userId:${userId}`
      );
      // Retrieve the user profile using an internal method
      const profile = await this.getUserProfileI(req, res, userId);

      // Respond with the retrieved profile data
      this.b.cdResp.data = profile;
      return await this.b.respond(req, res);
    } catch (e: any) {
      this.b.err.push(e.toString());
      const i = {
        messages: this.b.err,
        code: "UserService:getProfile",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }

  // Internal method to retrieve user profile
  async getUserProfileI(
    req,
    res,
    userId: number
  ): Promise<IUserProfile | null> {
    try {
      this.logger.logDebug("UserServices::getUserProfileI()/01");
      this.logger.logDebug("UserServices::getUserProfileI()/userId:", userId);
      // // Use BaseService to retrieve user profile
      // const result = await this.b.read(req, res, serviceInput);
      const user: UserModel[] = await this.getUserByID(req, res, userId);
      this.logger.logDebug(
        "UserServices::getUserProfileI()/user:",
        JSON.stringify(user)
      );
      this.logger.logDebug("UserServices::getUserProfileI()/02");
      if (user && user[0].userProfile) {
        this.logger.logDebug("UserServices::getUserProfileI()/03");
        delete user[0].password;
        // Create a deep copy of user[0].userProfile to avoid circular references
        let userProfileJSON: IUserProfile = cloneDeep(user[0]); // deep copy using lodash

        this.logger.logDebug("UserServices::getUserProfileI()/04");
        let userData: UserModel = cloneDeep(user[0]);
        // delete userData.userProfile;
        delete userData.password;
        userProfileJSON = cloneDeep(userData.userProfile) as IUserProfile;
        userProfileJSON.userData = cloneDeep(userData);
        delete(userProfileJSON.userData.userProfile);

        this.logger.logDebug("UserServices::getUserProfileI()/06");
        return userProfileJSON; // Return the cloned userProfileJSON
      } else {
        this.logger.logDebug("UserServices::getUserProfileI()/07");
        /**
         * If the profile is null update records to default then return the default profile
         */
        // update user profile with default
        const serviceInput: IServiceInput<any> = {
          serviceInstance: this,
          serviceModel: UserModel,
          docName: "UserService::getUserProfileI",
          dSource: 1,
          cmd: {
            action: "update",
            query: {
              where: { userId: user[0].userId },
              update: { userProfile: JSON.stringify(userProfileDefault) },
            },
          },
        };
        this.logger.logDebug(
          "UserService::updateCurrentUserProfile()/serviceInput:",
          serviceInput
        );
        // const ret = await this.b.updateJSONColumn(req, res, serviceInput)
        const updateRet = await this.updateI(req, res, serviceInput);
        this.logger.logDebug(
          "UserService::getUserProfileI()/updateRet:",
          updateRet
        );
        if (updateRet.affected > 0) {
          return userProfileDefault;
        } else {
          return null;
        }
      }
    } catch (e: any) {
      this.logger.logDebug("UserServices::getUserProfileI()/08");
      this.b.err.push(`The user provided is invalid; ${e.toString()}`);
      const i = {
        messages: this.b.err,
        code: "UserService:getProfile",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }

  // Internal method to handle profile updates
  async updateUserProfileI(
    req,
    res,
    userId: string,
    newProfileData: Partial<IUserProfile>
  ) {
    try {
      // Use BaseService method to handle JSON updates for user_profile field
      const serviceInput = {
        serviceModel: this.db.user,
        cmd: {
          query: {
            where: { user_id: userId },
            update: { user_profile: newProfileData },
          },
        },
      };

      await this.b.updateJSONColumnQB(
        req,
        res,
        serviceInput,
        "user_profile",
        newProfileData
      );
      return newProfileData; // Return updated profile
    } catch (error) {
      throw new Error(`Error updating user profile: ${error.message}`);
    }
  }

  // Helper method to validate profile data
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

  // Internal helper method to get a user by ID
  async getUserByIdI(uid: number): Promise<UserModel> {
    return await this.db.user.findOne({ where: { userId: uid } });
  }
}

```

////////////////////////////////////////

cd-ai directory structure
```sh
emp-12@emp-12 ~/c/cd-api (main)> tree src/CdApi/app/cd-ai/
src/CdApi/app/cd-ai/
├── CHANGELOG.md
├── controllers
│   ├── cd-ai.controller.ts
│   ├── cd-ai-type.controller.ts
│   ├── cd-ai-usage-logs.controller.ts
│   └── cd-ai-usage-logs-type.controller.ts
├── LICENSE
├── models
│   ├── cd-ai.model.ts
│   ├── cd-ai-type.model.ts
│   ├── cd-ai-usage-logs.model.ts
│   ├── cd-ai-usage-logs-type.model.ts
│   ├── cd-ai-usage-logs-view.model.ts
│   └── cd-ai-view.model.ts
├── package.json
├── README.md
└── services
    ├── cd-ai.service.ts
    ├── cd-ai-type.service.ts
    ├── cd-ai-usage-logs.service.ts
    └── cd-ai-usage-logs-type.service.ts

```

////////////////////////////////////////
Below are the controller, model and service.
```ts
import { BaseService } from "../../../sys/base/base.service.js";
import {
  IQuery,
  IRespInfo,
  ICdRequest,
  IServiceInput,
} from "../../../sys/base/i-base.js";
import { Logging } from "../../../sys/base/winston.log.js";
import { CdAiService } from "../services/cd-ai.service.js";
import { CdAiTypeService } from "../services/cd-ai-type.service.js";
import { CdAiUsageLogsService } from "../services/cd-ai-usage-logs.service.js";
import { CdAiUsageLogsTypeService } from "../services/cd-ai-usage-logs-type.service.js";

export class CdAiController {
  private b: BaseService;

  private svCdAi: CdAiService;

  private svCdAiType: CdAiTypeService;

  // <<cd:method:constructor:start>>
  /**
   * Note that in corpdesk, dependency injection is not used.
   * Instead, we instantiate the services directly in the controller.
   * It is also discouraged to use the `new` keyword in the constructor, unless absolutely necessary.
   * It is best to apply new() in the specific methods where the service is needed.
   */
  constructor() {
    this.b = new BaseService();
    /**
     * Services can be initialized here, but it is better to do so in the methods where they are needed.
     * This avoids potential issues with circular dependencies and keeps the controller lightweight.
     */
    this.svCdAi = new CdAiService();
    this.svCdAiType = new CdAiTypeService();
  }
  // <<cd:method:constructor:end>>

  // <<cd:method:Create:start>>
  /**
     * This is a controller method for cd-api module.
     * Controller methods act as entrypoint to requests and responses from remote consumers.
     * So it is usually advisable to:
     * 1. Do a try-catch block to handle errors gracefully.
     * 2. Give an example of sample json request.
     * {
            "ctx": "App",
            "m": "CdAi",
            "c": "CdAi",
            "a": "Create",
            "dat": {
                "f_vals": [
                    {
                        "data": {
                            "cdAiStatName": "/src/CdApi/sys/moduleman",
                            "CdAiTypeId": "7ae902cd-5bc5-493b-a739-125f10ca0268",
                            "parentModuleGuid": "00e7c6a8-83e4-40e2-bd27-51fcff9ce63b"
                        }
                    }
                ],
                "token": "3ffd785f-e885-4d37-addf-0e24379af338"
            },
            "args": {}
        }
     * @param req
     * @param res
     */
  async Create(req: any, res: any) {
    try {
      await this.svCdAi.create(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "CdAiController:Create");
    }
  }
  // <<cd:method:Create:end>>

  // <<cd:method:Get:start>>
  /**
     * This is a controller method to fetch CdAi data.
     * The query property has obects whose interface is based on the IQuery interface.
     * Corpdesk IQuery interfce is structured around sql querying models.
     * You can set 'select', 'where', 'take', 'skip' and other properties.
     * {
            "ctx": "App",
            "m": "CdAi",
            "c": "CdAi",
            "a": "Get",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "where": {"cdAiStatName": "Kenya"}
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": null
        }

        curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App", "m": "CdAis","c": "CdAi","a": "Get","dat": {"f_vals": [{"query": {"where": {"cdAiStatName": "Kenya"}}}],"token":"08f45393-c10e-4edd-af2c-bae1746247a1"},"args": null}' http://localhost:3001 -v  | jq '.'
     * @param req
     * @param res
     */
  async Get(req: any, res: any) {
    try {
      await this.svCdAi.get(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "CdAiController:Get");
    }
  }
  // <<cd:method:Get:end>>

  // <<cd:method:GetType:start>>
  /**
     * This is a controller method to fetch CdAi Type data.
     * {
            "ctx": "App",
            "m": "CdAis",
            "c": "CdAi",
            "a": "GetType",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "where": {"cdAiTypeId": 100}
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": null
        }

        curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App","m": "CdAis","c": "CdAi","a": "GetType","dat":{"f_vals": [{"query":{"where": {"cdAiTypeId":100}}}],"token":"08f45393-c10e-4edd-af2c-bae1746247a1"},"args": null}' http://localhost:3001 -v  | jq '.'
     * @param req
     * @param res
     */
  async GetType(req: any, res: any) {
    try {
      // await this.svCdAi.getCdAiType(req, res);
      await this.svCdAi.getType(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "CdAiController:Get");
    }
  }
  // <<cd:method:GetType:end>>

  // <<cd:method:GetCount:start>>
  /** Pageable request:
     *  Get count is used by controller method to apply pagable queries.
     *  Part of the return is also a count of records.
     *  'QB' on the name signify use of typeorm Query Builder.
     * {
            "ctx": "App",
            "m": "CdAis",
            "c": "CdAi",
            "a": "GetCount",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "select":["cdAiStatId","cdAiStatGuid"],
                            "where": {},
                            "take": 5,
                            "skip": 1
                            }
                    }
                ],
                "token": "29947F3F-FF52-9659-F24C-90D716BC77B2"
            },
            "args": null
        }

     curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App","m": "CdAis","c": "CdAi","a": "GetCount","dat": {"f_vals": [{"query": {"select":["cdAiStatId","cdAiStatGuid"],"where": {}, "take":5,"skip": 1}}],"token": "08f45393-c10e-4edd-af2c-bae1746247a1"},"args": null}' http://localhost:3001 -v  | jq '.'

     * @param req
     * @param res
     */
  async GetCount(req: any, res: any) {
    try {
      await this.svCdAi.getCount(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "CdAiController:GetCount");
    }
  }
  // <<cd:method:GetCount:end>>

  // <<cd:method:GetPaged:start>>
  /** Pageable request:
     * GetCount without 'QB' is a pagable query without use of typeorm Query Builder
     * {
            "ctx": "App",
            "m": "CdAis",
            "c": "CdAi",
            "a": "GetPaged",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "select":["cdAiStatId","cdAiStatGuid"],
                            "where": {},
                            "take": 5,
                            "skip": 1
                            }
                    }
                ],
                "token": "29947F3F-FF52-9659-F24C-90D716BC77B2"
            },
            "args": null
        }

     curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App","m": "CdAis","c": "CdAi","a": "GetPaged","dat": {"f_vals": [{"query": {"select":["cdAiStatId","cdAiStatGuid"],"where": {}, "take":5,"skip": 1}}],"token": "08f45393-c10e-4edd-af2c-bae1746247a1"},"args": null}' http://localhost:3001 -v  | jq '.'

     * @param req
     * @param res
     */
  async GetPaged(req: any, res: any) {
    try {
      await this.svCdAi.getPaged(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "CdAiController:GetPaged");
    }
  }
  // <<cd:method:GetPaged:end>>

  // <<cd:method:Update:start>>
  /**
     * This is the controller method for updating records.
     * It used IQuery interface for update configuration.
     * IQuery is built with sql key words eg update, where
     * {
            "ctx": "App",
            "m": "CdAis",
            "c": "CdAi",
            "a": "Update",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "update": {
                                "cdAiAssets": null
                            },
                            "where": {
                                "cdAiStatId": 1
                            }
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": {}
        }

     * curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App","m": "CdAis","c": "CdAi","a": "Update","dat": {"f_vals": [{"query": {"update": {"cdAiAssets": null},"where": {"cdAiStatId": 1}}}],"token": "08f45393-c10e-4edd-af2c-bae1746247a1"},"args": {}}' http://localhost:3001 -v  | jq '.'
     * @param req
     * @param res
     */
  async Update(req: any, res: any) {
    console.log("CdAiController::Update()/01");
    try {
      console.log("CdAiController::Update()/02");
      await this.svCdAi.update(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "ModuleController:Update");
    }
  }
  // <<cd:method:Update:end>>

  // <<cd:method:Delete:start>>
  /**
     * This is the controller method for delete. The design is similar to update method.
     * {
            "ctx": "App",
            "m": "CdAis",
            "c": "CdAi",
            "a": "Delete",
            "dat": {
                "f_vals": [
                    {
                        "query": {
                            "where": {"cdAiStatId": 69}
                        }
                    }
                ],
                "token": "08f45393-c10e-4edd-af2c-bae1746247a1"
            },
            "args": null
        }
     * curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App","m": "CdAis","c": "CdAi","a": "Delete","dat": {"f_vals": [{"query": {"where": {"cdAiStatId": 69}}}],"token": "08f45393-c10e-4edd-af2c-bae1746247a1"},"args": {}}' http://localhost:3001 -v  | jq '.'
     * @param req
     * @param res
     */
  async Delete(req: any, res: any) {
    try {
      await this.svCdAi.delete(req, res);
    } catch (e: any) {
      await this.b.serviceErr(req, res, e, "ModuleController:Update");
    }
  }
  // <<cd:method:Delete:end>>

  // <<cd:method:PromptQuery:start>>
  async PromptQuery(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:PromptQuery:end>>

  // <<cd:method:CheckTokenBalance:start>>
  async CheckTokenBalance(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:CheckTokenBalance:end>>

  // <<cd:method:GetUserProfile:start>>
  async GetUserProfile(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:GetUserProfile:end>>
}

```

```ts
import { Entity, Column, PrimaryGeneratedColumn } from "typeorm";
import { v4 as uuidv4 } from "uuid";

@Entity({
  name: "cd_ai",
  synchronize: false,
})
export class CdAiModel {
  @PrimaryGeneratedColumn({
    name: "cd_ai_id",
  })
  cdAiId!: number;

  @Column({
    name: "cd_ai_guid",
    default: "uuid",
  })
  cdAiGuid!: string;

  @Column({
    name: "cd_ai_name",
  })
  cdAiName!: string;

  @Column({
    name: "cd_ai_description",
  })
  cdAiDescription!: string;

  @Column({
    name: "cd_ai_type_id",
  })
  cdAiTypeId!: number;

  @Column({
    name: "doc_id",
  })
  docId!: number;

  @Column({
    name: "cd_ai_enabled",
    default: true,
  })
  cdAiEnabled!: boolean;
}

```

```ts
import { BaseService } from "../../../sys/base/base.service.js";
import {
  IQuery,
  IRespInfo,
  ICdRequest,
  IServiceInput,
} from "../../../sys/base/i-base.js";
import { Logging } from "../../../sys/base/winston.log.js";
import { ValidationRulesBuilder } from "../../../sys/base/validation-rules-builder";
import { SessionService } from "../../../sys/user/services/session.service.js";
import { CdAiModel } from "../models/cd-ai.model.js";
import { CdAiTypeModel } from "../models/cd-ai-type.model.js";
import { CdAiViewModel } from "../models/cd-ai-view.model.js";
import { CdAiUsageLogsModel } from "../models/cd-ai-usage-logs.model.js";
import { CdAiUsageLogsTypeModel } from "../models/cd-ai-usage-logs-type.model.js";
import { CdAiUsageLogsViewModel } from "../models/cd-ai-usage-logs-view.model.js";

export class CdAiService {
  logger: Logging;
  b: BaseService;
  cdToken: string;
  uid: number;
  serviceModel: CdAiModel;
  svSess: SessionService;
  validationCreateParams: any;
  cRules: any = {
    required: ["cdAiName", "cdAiTypeId"],
    noDuplicate: ["cdAiName", "cdAiTypeId"],
  };

  // <<cd:method:constructor:start>>
  constructor() {
    this.b = new BaseService();
    this.logger = new Logging();
    this.serviceModel = new CdAiModel();
  }
  // <<cd:method:constructor:end>>

  // <<cd:method:beforeUpdate:start>>
  /**
   * harmonise any data that can
   * result in type error;
   * @param q
   * @returns
   */
  beforeUpdate(q: any) {
    if (q.update?.CdAiEnabled === "") {
      q.update.CdAiEnabled = null;
    }
    return q;
  }
  // <<cd:method:beforeUpdate:end>>

  // <<cd:method:create:start>>
  /**
     * Create from new company:
     *  - Create company, then create cdAi
     * 
     * Create from existing company
     *  - select company then create cdAi
    * {
       "ctx": "App",
       "m": "CdAis",
       "c": "CdAi",
       "a": "Create",
       "dat": {
           "f_vals": [
           {
               "data": {
                   "cdAiGuid":"",
                   "cdAiName": "Benin", 
               }
           }
           ],
           "token": "3ffd785f-e885-4d37-addf-0e24379af338"
       },
       "args": {}
       }
    * @param req
    * @param res
    */
  async create(req: Request, res: Response) {
    const svSess = new SessionService();
    const fValsArray = req.body.dat.f_vals || [];
    const results: any[] = [];

    // Build rules + existence map once
    const { rules, existenceMap } = new ValidationRulesBuilder()
      .require(...this.cRules.required)
      .noDuplicate(...this.cRules.noDuplicate)
      .build();

    const validationCreateParams = {
      controllerInstance: this,
      model: CdAiModel,
    };

    for (let fVal of fValsArray) {
      req.body.dat.f_vals = [fVal];

      if (
        await this.b.validateCreateGeneric(
          req,
          res,
          rules,
          existenceMap,
          validationCreateParams,
        )
      ) {
        // Success path
        const pl: CdAiModel = this.b.getPlData(req);

        await this.b.beforeCreateGeneric(req, {
          cdAiGuid: "GUID",
          cdAiEnabled: true,
          cdAiTypeId: 108,
        });

        const serviceInput = this.b.serviceInputCRUD(this);
        const respData = await this.b.create(req, res, serviceInput);
        results.push(respData);
      } else {
        // Failure path
        this.b.i.app_msg = `Validation failed`;
        this.b.err.push(this.b.i.app_msg);
        await this.b.setAppState(false, this.b.i, svSess.sessResp);
      }
    }

    if (this.b.err.length > 0) {
      this.b.cdResp.app_state.info.messages = this.b.err;
      await this.b.setAppState(false, this.b.i, svSess.sessResp);
    } else {
      await this.b.setAppState(true, this.b.i, svSess.sessResp);
    }

    this.b.cdResp.data = results;
    await this.b.respond(req, res);
  }
  // <<cd:method:create:end>>

  // <<cd:method:validateCreate:start>>
  async validateCreate(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:validateCreate:end>>

  // <<cd:method:cdAiExists:start>>
  async cdAiExists(): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:cdAiExists:end>>

  // <<cd:method:get:start>>
  /**
   *
   * curl test:
   * curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App", "m": "CdAis","c": "CdAi","a": "Get","dat": {"f_vals": [{"query": {"where": {"cdAiName": "Kenya"}}}],"token":"08f45393-c10e-4edd-af2c-bae1746247a1"},"args": null}' http://localhost:3001 -v  | jq '.'
   * @param req
   * @param res
   * @param q
   */
  async get(req: Request, res: Response, q?: IQuery): Promise<any> {
    if (q === null) {
      q = this.b.getQuery(req);
    }
    // const serviceInput = siGet(q,this)
    this.serviceModel = new CdAiModel();
    const serviceInput: IServiceInput<CdAiModel> = this.b.serviceInputGet(
      q,
      `CdAiService:getCdAi`,
      CdAiModel,
    );
    serviceInput.serviceModelInstance = this.serviceModel;
    serviceInput.serviceModel = CdAiModel;
    try {
      const r = await this.b.read(req, res, serviceInput);
      this.b.successResponse(req, res, r);
    } catch (e: any) {
      this.b.err.push((e as Error).toString());
      const i = {
        messages: this.b.err,
        code: "BaseService:update",
        app_msg: "",
      };
      await this.b.serviceErr(req, res, e, i.code);
      await this.b.respond(req, res);
    }
  }
  // <<cd:method:get:end>>

  // <<cd:method:getCount:start>>
  getCount(req: Request, res: Response) {
    const q = this.b.getQuery(req);
    console.log("CdAiService::getCount/q:", q);
    const serviceInput = {
      serviceModel: CdAiModel,
      docName: "CdAiService::getCount$",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    this.b.readCount$(req, res, serviceInput).subscribe((r: any) => {
      this.b.i.code = "CdAiService::getCount";
      const svSess = new SessionService();
      svSess.sessResp.cd_token = (req as any).post.dat.token;
      svSess.sessResp.ttl = svSess.getTtl();
      this.b.setAppState(true, this.b.i, svSess.sessResp);
      this.b.cdResp.data = r;
      this.b.respond(req, res);
    });
  }
  // <<cd:method:getCount:end>>

  // <<cd:method:getPaged:start>>
  /**
   *
   * @param req
   * @param res
   */
  getPaged(req: Request, res: Response) {
    const q = this.b.getQuery(req);
    const serviceInput = {
      serviceModel: CdAiViewModel,
      docName: "CdAiService::getCdAiPaged",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    this.b.readCount$(req, res, serviceInput).subscribe((r: any) => {
      this.b.i.code = "CdAiService::getPaged";
      const svSess = new SessionService();
      svSess.sessResp.cd_token = (req as any).post.dat.token;
      svSess.sessResp.ttl = svSess.getTtl();
      this.b.setAppState(true, this.b.i, svSess.sessResp);
      this.b.cdResp.data = r;
      this.b.respond(req, res);
    });
  }
  // <<cd:method:getPaged:end>>

  // <<cd:method:getQB:start>>
  getQB(req: Request, res: Response) {
    this.b.entityAdapter.registerMappingFromEntity(CdAiViewModel);
    const q = this.b.getQuery(req);
    const serviceInput = {
      serviceModel: CdAiViewModel,
      docName: "CdAiService::getQB",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };

    this.b.readQB$(req, res, serviceInput).subscribe((r: any) => {
      this.b.i.code = serviceInput.docName;
      const svSess = new SessionService();
      svSess.sessResp.cd_token = (req as any).post.dat.token;
      svSess.sessResp.ttl = svSess.getTtl();
      this.b.setAppState(true, this.b.i, svSess.sessResp);
      this.b.cdResp.data = r;
      this.b.respond(req, res);
    });
  }
  // <<cd:method:getQB:end>>

  // <<cd:method:getType:start>>
  /**
   *
   * curl test:
   * curl -k -X POST -H 'Content-Type: application/json' -d '{"ctx": "App","m": "CdAis","c": "CdAi","a": "GetType","dat":{"f_vals": [{"query":{"where": {"cdAiTypeId":100}}}],"token":"08f45393-c10e-4edd-af2c-bae1746247a1"},"args": null}' http://localhost:3001 -v  | jq '.'
   * @param req
   * @param res
   */
  getType(req: Request, res: Response) {
    const q = this.b.getQuery(req);
    const serviceInput = {
      serviceModel: CdAiTypeModel,
      docName: "CdAiService::getType",
      cmd: {
        action: "find",
        query: q,
      },
      dSource: 1,
    };
    try {
      this.b.read$(req, res, serviceInput).subscribe((r: any) => {
        // this.logger.logInfo('CdAiService::read$()/r:', r)
        this.b.i.code = "CdAiController::getType";
        const svSess = new SessionService();
        svSess.sessResp.cd_token = (req as any).post.dat.token;
        svSess.sessResp.ttl = svSess.getTtl();
        this.b.setAppState(true, this.b.i, svSess.sessResp);
        this.b.cdResp.data = r;
        this.b.respond(req, res);
      });
    } catch (e: any) {
      this.b.err.push((e as Error).toString());
      const i = {
        messages: this.b.err,
        code: "CdAiController:getType",
        app_msg: "",
      };
      this.b.serviceErr(req, res, e, i.code);
      this.b.respond(req, res);
    }
  }
  // <<cd:method:getType:end>>

  // <<cd:method:getCdAiProfile:start>>
  async getCdAiProfile(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:getCdAiProfile:end>>

  // <<cd:method:getCdAiProfileByToken:start>>
  async getCdAiProfileByToken(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:getCdAiProfileByToken:end>>

  // <<cd:method:getScopedCdAi:start>>
  async getScopedCdAi(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:getScopedCdAi:end>>

  // <<cd:method:updateCdAiProfile:start>>
  async updateCdAiProfile(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:updateCdAiProfile:end>>

  // <<cd:method:update:start>>
  update(req: Request, res: Response) {
    // this.logger.logInfo('CdAiService::update()/01');
    let q = this.b.getQuery(req);
    q = this.beforeUpdate(q);
    const serviceInput = {
      serviceModel: CdAiModel,
      docName: "CdAiService::update",
      cmd: {
        action: "update",
        query: q,
      },
      dSource: 1,
    };
    // this.logger.logInfo('CdAiService::update()/02')
    this.b.update$(req, res, serviceInput).subscribe((ret: any) => {
      this.b.cdResp.data = ret;
      this.b.respond(req, res);
    });
  }
  // <<cd:method:update:end>>

  // <<cd:method:delete:start>>
  delete(req: Request, res: Response) {
    const q = this.b.getQuery(req);
    const serviceInput = {
      serviceModel: CdAiModel,
      docName: "CdAiService::delete",
      cmd: {
        action: "delete",
        query: q,
      },
      dSource: 1,
    };

    this.b.delete$(req, res, serviceInput).subscribe((ret: any) => {
      this.b.cdResp.data = ret;
      this.b.respond(req, res);
    });
  }
  // <<cd:method:delete:end>>

  // <<cd:method:activateCdAi:start>>
  async activateCdAi(): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:activateCdAi:end>>

  // <<cd:method:promptQuery:start>>
  async promptQuery(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:promptQuery:end>>

  // <<cd:method:checkTokenBalance:start>>
  async checkTokenBalance(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:checkTokenBalance:end>>

  // <<cd:method:getUserProfile:start>>
  async getUserProfile(req: Request, res: Response): Promise<void> {
    // TODO: implement
  }
  // <<cd:method:getUserProfile:end>>
}

```

/////////////////////////////////////

You can see that we already have some foundation to start with.
Before I forget, the tree command left the .cd directory.
Note that we had not enforced for it to have module descriptor.
Module descriptors in .cd directory will also ensure appdescriptor is lean and mean.
Appdescriptor does not have to have all the module details.
I am thinking before we get to promptQuery, we need to create some method for ai api session initialization.
This was fully implemented in cd-cli. Optionally you can just need to port the codes or give you proposal here.
As you work on this know that in the ICdResponse, there is allocation for corpdesk session data.

```sh
emp-12@emp-12 ~/c/cd-api (main)> tree src/CdApi/app/cd-ai/.cd
src/CdApi/app/cd-ai/.cd
├── changelog.json
├── doc.json
└── roadmap.json
```

/////////////////////////////////////

- I have a directory that is not tracked by git.
  This project is called cd-cli.
  The modules in cd-cli/src/CdCli/app are feature modules and may be installed from other repositories and as such are not meant to be tracked by cd-cli.
  See the .gitignore setting.
  I need some guide on how to create a seperate repository for the directory/module cd-ai-pwa.
  While the file is not being tracked in the project, I need to be able to cd to the directory and do git push or pull.

```sh
emp-12@emp-12 ~/c/s/C/a/cd-ai-pwa (main)> pwd
/home/emp-12/cd-cli/src/CdCli/app/cd-ai-pwa
emp-12@emp-12 ~/cd-cli (main)> cd src/CdCli/app/cd-ai-pwa/
emp-12@emp-12 ~/c/s/C/a/cd-ai-pwa (main)> git remote -v
origin  https://github.com/corpdesk/cd-cli.git (fetch)
origin  https://github.com/corpdesk/cd-cli.git (push)
emp-12@emp-12 ~/c/s/C/a/cd-ai-pwa (main)> git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   ../../../../sdk/docs/corpdesk cli documentation.md
        deleted:    ../../../../sdk/docs/corpdesk-context.ms
        deleted:    ../../../../sdk/docs/corpdesk-rfc-0001.md
        deleted:    ../../../../sdk/docs/corpdesk-rfc-0002.md
        deleted:    ../../../../sdk/docs/corpdesk-rfc-0004.md
        deleted:    ../../../../sdk/docs/corpdesk-rfc-0005.md
        modified:   ../../sys/dev-descriptor/models/base-descriptor.model.ts
        modified:   ../../sys/dev-descriptor/services/cd-app.service.ts
        modified:   ../../sys/dev-mode/dev-mode-commands/index.ts
        modified:   ../../../main.ts

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ../../../../sdk/docs/corpdesk-context.md
        ../../../../sdk/docs/corpdesk-rfc-0001_architecture_and_conventions.md
        ../../../../sdk/docs/corpdesk-rfc-0002_scafold_and_automation.md
        ../../../../sdk/docs/corpdesk-rfc-0004_cd-sio.md
        ../../../../sdk/docs/corpdesk-rfc-0005v1_cd-shell_ui.md
        ../../../../sdk/docs/corpdesk-rfc-0005v2_cd-shell_ui.md
        ../../../../sdk/docs/corpdesk-rfc-0005v3_cd-shell_ui.md
        ../../../../sdk/docs/prompt_layer_1.md
        ../../../../sdk/docs/prompt_layer_2_1.md
        ../../../../sdk/docs/prompts.md

no changes added to commit (use "git add" and/or "git commit -a")
emp-12@emp-12 ~/c/s/C/a/cd-ai-pwa (main)> 
```

.gitignore setting
```sh
node_modules
dist
types
.idea
.DS_Store
src/templates
# Ignore everything in app except the .gitkeep
src/CdCli/app/*
!src/CdCli/app/.gitkeep
# .env for automated uploads
src/devops-scripts/cd-api/env_*
.env

```

- can I share the zip file
- h

/////////////////////////////////////////
Below are some of the source codes that were used.
They just offered a starting point but most were never implemented fully.
```ts
// src/CdCli/app/cd-ai/controllers/cd-ai.controller.ts

import { CdAiService } from '../services/cd-ai.service.js';
import { CdAiPromptRequest, CdAiPromptResponse } from '../models/cd-ai.model.js';
import { QueueWatcherService } from '../services/queue-watcher.service.js';
import { BudgetGuardService } from '../services/budget-guard.service.js';
import { AiServiceRegistry } from '../services/cd-ai-registry.service.js';
import CdLog from '../../../sys/cd-comm/controllers/cd-logger.controller.js';

export class CdAiController {

  /**
   * Initializes the AI runtime environment, including starting the queue watcher and initializing all registered AI services.
   * Also checks the budget status of each service and logs warnings if budgets are low.
   * This method should be called once during application startup to ensure the AI runtime is ready to handle requests.
   */
  static async initAiRuntime(): Promise<void> {
    console.log('[cd-ai] Initializing AI runtime...');
    await QueueWatcherService.start();

    const services = AiServiceRegistry.getAllServices();
    for (const service of services) {
      await service.init();
      const budget = await service.getBudgetStatus();

      if (budget.remaining < 10) {
        CdLog.warning(`[${service.name}] Budget running low!`);
      } else {
        CdLog.debug(
          `[${service.name}] Budget OK. Remaining: ${budget.remaining}`,
        );
      }
    }

    BudgetGuardService.start(); // if it still serves general monitoring
  }

  static async prompt(req: CdAiPromptRequest): Promise<CdAiPromptResponse> {
    return await CdAiService.sendPrompt(req);
  }
}

```

```ts
// src/CdCli/app/cd-ai/controllers/cd-gemini.controller.ts

import { CdCliProfileService } from '../../../sys/cd-cli/services/cd-cli-profile.service.js';
import { SessonController } from '../../../sys/user/controllers/session.controller.js';
import { CdCliProfileController } from '../../../sys/cd-cli/controllers/cd-cli-profile.cointroller.js';
import { CdAiService } from '../services/cd-ai.service.js';
import CdLog from '../../../sys/cd-comm/controllers/cd-logger.controller.js';
import config from '../../../../config.js';
import { CdAiPromptRequest } from '../models/cd-ai.model.js';
import { GeminiChatMessage } from '../models/cd-gemini.model.js';

export class CdGeminiController {
  ctlSession = new SessonController();
  svCdCliProfile = new CdCliProfileService();
  cdToken = '';

  constructor() {
    this.init();
  }

  async init(): Promise<void> {
    const ctlCdCliProfile = new CdCliProfileController();
    const profileRet = await ctlCdCliProfile.loadProfiles();
    if (!profileRet.state) {
      CdLog.error(`Failed to load profiles: ${profileRet.message}`);
      return;
    }

    const sess = await this.ctlSession.getSession(config.cdApiLocal);
    if (sess && sess.cd_token) {
      this.cdToken = sess.cd_token;
      CdLog.info('cdToken has been set for Gemini controller');
    } else {
      CdLog.error('There is a problem setting cdToken');
    }
  }

  async createModuleDescriptor(): Promise<void> {
    const prompt =
      'Create a module descriptor for a warehouse management system';
    const response = await this.sendGeminiPrompt(prompt);
    CdLog.info(`Module Descriptor:\n${response}`);
  }

  async generateCodeFromDescriptor(): Promise<void> {
    const prompt = 'Given the descriptor, generate a service in Python';
    const response = await this.sendGeminiPrompt(prompt);
    CdLog.info(`Generated Code:\n${response}`);
  }

  async generateFromPrompt(prompt: string): Promise<string> {
    const response = await this.sendGeminiPrompt(prompt);
    CdLog.info(`Generated Output:\n${response}`);
    return response;
  }

  async debugCodeBlock(): Promise<void> {
    const prompt = `This JavaScript code has a bug. Help debug:\n\nconst arr = [1, 2, 3]; for (var i = 0; i <= arr.length; i++) { console.log(arr[i]); }`;
    const response = await this.sendGeminiPrompt(prompt);
    CdLog.info(`Debug Result:\n${response}`);
  }

  async chatInteraction(): Promise<void> {
    const messages: GeminiChatMessage[] = [
      {
        role: 'user',
        parts: [
          { text: 'What are the key differences between NodeJS and Deno?' },
        ],
      },
    ];

    const cdAiMessages = messages.map((msg) => ({
      role: msg.role,
      content:
        msg.parts && msg.parts.length > 0 && msg.parts[0].text
          ? msg.parts[0].text
          : '',
    }));

    const response = await CdAiService.sendPrompt({
      provider: 'gemini',
      type: 'chat',
      messages: cdAiMessages,
    });

    if (response.success) {
      CdLog.info(`Chat Response:\n${response.data}`);
    } else {
      CdLog.error(`Chat failed: ${response.message}`);
    }
  }

  private async sendGeminiPrompt(prompt: string): Promise<string> {
    const request: CdAiPromptRequest = {
      provider: 'gemini',
      type: 'chat', // Assuming 'chat' is the primary interaction type for Gemini's text generation
      prompt,
    };

    const result = await CdAiService.sendPrompt(request);

    if (!result.success) {
      CdLog.error(`Prompt failed: ${result.message}`);
      return '❌ Error processing prompt.';
    }

    return result.data ?? '⚠️ No response data.';
  }
}

```

```ts
// src/CdCli/app/cd-ai/services/queue-watcher.service.ts

import CdLog from '../../../sys/cd-comm/controllers/cd-logger.controller.js';
import { QueueWatcherConfig, QueuedTask } from '../models/queue-watcher.model.js';
import { CdAiLogRouterService } from './cd-ai-log-router.service.js';

export class QueueWatcherService {
  private static interval: NodeJS.Timeout | null = null;
  private static config: QueueWatcherConfig = {
    intervalMs: 5000,
  };

  static start(): void {
    if (this.interval) return;

    CdLog.aiInfo('[QueueWatcher] Starting...');
    this.interval = setInterval(
      () => this.watchQueue(),
      this.config.intervalMs,
    );
  }

  static stop(): void {
    if (this.interval) {
      clearInterval(this.interval);
      this.interval = null;
      CdLog.aiInfo('[QueueWatcher] Stopped.');
    }
  }

  private static async watchQueue(): Promise<void> {
    CdLog.aiDebug('[QueueWatcher] Checking for tasks...');
    CdAiLogRouterService.push('[QueueWatcher] Checking for tasks...');
    // In real implementation, fetch from task queue
    // Simulate with dummy task
    const task: QueuedTask = {
      id: 'task-1',
      type: 'generateCode',
      payload: { prompt: 'Generate login controller' },
      status: 'pending',
    };

    CdLog.aiInfo(`[QueueWatcher] Found task: ${task.id}`);
    CdAiLogRouterService.push(`[QueueWatcher] Found task: ${task.id}`);
    // Process logic here
  }
}

```

```ts
import { CdAiServiceInterface } from '../models/cd-ai.model.js';

export class AiServiceRegistry {
  private static registry = new Map<string, CdAiServiceInterface>();

  static register(service: CdAiServiceInterface) {
    this.registry.set(service.type, service);
  }

  static getAllServices(): CdAiServiceInterface[] {
    return Array.from(this.registry.values());
  }

  static getService(type: string): CdAiServiceInterface | undefined {
    return this.registry.get(type);
  }
}

```

```ts
// src/CdCli/app/cd-ai/services/budget-guard.service.ts

import CdLog from '../../../sys/cd-comm/controllers/cd-logger.controller.js';
import { BudgetStatus } from '../models/budget-guard.model.js';
import { CdAiLogRouterService } from './cd-ai-log-router.service.js';

export class BudgetGuardService {
  static start(): void {
    // CdLog.aiInfo('[BudgetGuard] Monitoring AI budget usage...');
    CdAiLogRouterService.push('[BudgetGuard] Monitoring AI budget usage...');
    // Real implementation would check persistent usage data
    const budget: BudgetStatus = {
      used: 20,
      limit: 100,
      remaining: 80,
    };

    if (budget.remaining < 10) {
      CdAiLogRouterService.push('[BudgetGuard] Budget running low!');
    } else {
      CdAiLogRouterService.push(
        `[BudgetGuard] Budget OK. Remaining: ${budget.remaining}`,
      );
    }
  }
}

```

/////////////////////////////

Some relevant interfaces
```ts
// src/CdCli/app/cd-ai/models/cd-ai.model.ts

import { CdAiLogRouterService } from '../services/cd-ai-log-router.service.js';
import { BudgetStatus } from './budget-guard.model.js';

export interface CdAiPromptRequest {
  provider: 'openai' | 'gemini' | 'deepseek';
  type: 'chat' | 'code' | 'image' | 'audio' | 'video';
  model?: string;
  messages?: CdAiMessage[]; // Always unified shape
  prompt?: string;
  temperature?: number;
  maxTokens?: number;
  context?: Record<string, any>;
  files?: Array<{ name: string; type: string; data: string }>;
}

export interface CdAiMessage {
  role: 'user' | 'assistant' | 'system' | 'model';
  content: string;
  parts?: string[]; // Optional for Gemini
}

export interface CdAiPromptResponse {
  success: boolean;
  message: string;
  content?: string;
  data?: any; // For images, audio, etc.
  usage?: {
    tokensUsed?: number;
    estimatedCost?: number;
  };
}

export interface CdAiServiceInterface {
  readonly name: string;
  readonly type: string;
  init(): Promise<void>;
  getBudgetStatus(): Promise<BudgetStatus>;
}


export const CD_AI_LOGS_CMD = {
  name: 'logs',
  description: 'Access internal AI logs.',
  subcommands: [
    {
      name: 'ai',
      description: 'Show buffered background logs from the AI module.',
      action: {
        execute: () => {
          const logs = CdAiLogRouterService.getLogs();
          if (logs.length === 0) {
            console.log('No logs found.');
            return;
          }

          logs.forEach((line) => console.log(line));
        },
      },
    },
  ],
};

```
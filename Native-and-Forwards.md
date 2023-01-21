This is a list of all the Natives and Forwards that are provided by ZContracts.

## Native API - Contracts/Events
| Function | Description |
| :---: | :---: |
| `bool SetClientContract(int client, char UUID[MAX_UUID_SIZE], bool dont_save = false, bool dont_notify = false)` | Sets the active Contract of a client by UUID. If `dont_save` is true, a new session won't be saved for the client. If `dont_notify` is true, a description panel of the Contract won't be displayed to the client. |
| `bool SetClientContractStruct(int client, any new_contract[sizeof(Contract)], bool dont_save = false, bool dont_notify = false)` | Similar to SetClientContract, but the Contract can be set with a `Contract` struct instead of by UUID. |
| `bool GetClientContract(int client, any buffer[sizeof(Contract)]` | Grabs the current `Contract` struct for the client and stores it in a buffer. |
| `bool CallContrackerEvent(int client, char event[MAX_EVENT_SIZE], int value, bool can_combine = false)` | Sends an event to be processed for the client. This event is compared against the events defined in the clients active Contract and increment/reset logic is done if a match is found. If multiple of the same event are sent in succession by the client and the event is yet to be processed, the `value` field will be combined together and the newest event(s) will be discarded.  |

## Native API - Database
| Function | Description |
| :---: | :---: |
| `bool SetSessionDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE])` | Sets the active Contract of a user in the database by UUID. |
| `bool SetContractProgressDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE], int value)` | Sets the progress value of a users Contract in the database. This is used for "Contract-Progress" style Contracts which has one progress value for the entire Contract. |
| `bool SetObjectiveProgressDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE], int objective_id, int value)` | Sets the progress value of an Objective in a users Contract in the database. The progress value is used in "Objective-Progress" style Contracts to store the progress of each individual objective. The progress value in "Contract-Progress" style Contracts stores how many times an Objective has been fired (if not infinite). |
| `bool SaveClientContractProgress(int client, any ClientContract[sizeof(Contract)])` | Similar to SetContractProgressDatabase, but with intended for use while a client is on the server. |
| `bool SaveClientObjectiveProgress(int client, char UUID[MAX_UUID_SIZE], any ClientObjective[sizeof(ContractObjective)])` | Similar to SetObjectiveProgressDatabase, but with intended for use while a client is on the server. |
| `bool SetCompletedContractInfoDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE], any data[sizeof(CompletedContractInfo)])` | Sets completion data for a user in the database. The `CompletedContractInfo` struct contains information for how many times a Contract has been completed and if it's been reset to be completed by the user again. |
| `bool DeleteContractProgressDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE])` | Deletes all of the progress for a users Contract in the database. |
| `bool DeleteObjectiveProgressDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE], int objective_id)` | Deletes all of the progress for an Objective in the users Contract in the database. |
| `bool DeleteAllObjectiveProgressDatabase(char steamid64[64], char UUID[MAX_UUID_SIZE])` | Similar to DeleteObjectiveProgressDatabase, but it deletes any existing Objective data. |

## Forwards API - Contracts
| Function | Description |
| :---: | :---: |
| `void OnContractCompleted(int client, char UUID[MAX_UUID_SIZE], Contract hContract)` | Sent when a client completes a Contract. |
| `void OnContractObjectiveCompleted(int client, char UUID[MAX_UUID_SIZE], ContractObjective hObjective)` | Sent when a client completes an Objective in their Contract. |

## Forwards API - Database
| Function | Description |
| :---: | :---: |
| `bool OnContractPreSave(int client, char UUID[MAX_UUID_SIZE], Contract hContract)` | Called before a contract is saved to the database. This is not called for any low-level functions (e.g SetContractProgressDatabase). |
| `bool OnObjectivePreSave(int client, char UUID[MAX_UUID_SIZE], ContractObjective hObjective)` | Called before an Objective is saved to the database. This is not called for any low-level functions (e.g SetObjectiveProgressDatabase). |
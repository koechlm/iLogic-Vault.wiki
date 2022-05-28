* Get the local file's status in Vault.
* Validate the ErrorState = "None" to get all return values for vaulted files.
* Validate the ErrorState = (LocalFileNotFoundVaultFileNotFound|VaultFileNotFound) to validate files before first time check-in
* param name="LocalFullFileName": Local path and file name, e.g., ThisDoc.FullFileName
* returns: ErrorState only if file is not added to Vault yet; otherwise Vault's default file status enumerations of CheckOutState, ConsumableState, ErrorState, LocalEditsState, LockState, RevisionState, VersionState

Review the attached video on how to learn Vault's file status enums running the sample rule "iLogicVault_GetVaultFileStatus"

https://user-images.githubusercontent.com/19150039/170820504-299a51b0-a01a-473f-9148-4c1faaeb6418.mp4

.
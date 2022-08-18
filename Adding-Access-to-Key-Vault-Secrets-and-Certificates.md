# Key Vault Access Policies

By default, the Azure Demo Environment deployment will provide the example [ade-app](https://github.com/azuredemoenvironment/ade-app) with an [access policy](https://docs.microsoft.com/en-us/azure/key-vault/general/security-features#access-model-overview) that grants it permission to list and get secrets within the key vault. If you, or another application, needs to view, update, or create secrets in the key vault, you will first need to give your principal access to the key vault that was created. The following instructions will walk you through doing that:

> **Important**
> It is important to follow the principle of [least privilege](https://docs.microsoft.com/en-us/azure/active-directory/develop/secure-least-privileged-access) when assigning key vault permissions. You want to ensure that you are limiting access to your secrets to only the applications and users who truly need access. You also want to ensure that the actions they are allowed to perform match up with the ones they truly need to perform. 

> You will need either the Owner or User Access Administrator [Azure RBAC](https://docs.microsoft.com/en-us/azure/role-based-access-control/overview) roles on this key vault in order to follow these steps.  

1. Navigate to the key vault created during the ADE deployment process (most likely named something like `kv-ade-regionName-001`)
2. Click on "Access Policies" on the navigation menu ![Access Policies](images/key_vault_access_policy/step2.png)
3. Click "Add Access Policy"
4. Select the permissions applicable to your scenario. For example, if you are adding permissions for yourself to be able to manage secrets, select all the permissions under the "Secret permission" dropdown. You may also choose one of the pre-configured templates, if you'd like. ![Permissions](images/key_vault_access_policy/step4.png)
5. Click the "None selected" button under "Select principal" to select a principal to grant permissions to.
6. In the pane that appears on the right, search for a principal to grant access to. You may search by name, email address, or Active Directory Object ID. Select the principal(s) you'd like and click "Select". ![Select a principal](images/key_vault_access_policy/step6.png)
7. Click "Add"
8. Repeat steps 3-7 for any additional permissions you need to add. 
9. When you're finished, click "Save" at the top. **Do not forget this step, as your changes are not committed until you click save!** ![Save Button](images/key_vault_access_policy/step9.png)
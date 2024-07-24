# Managing API Keys on Augmend.com

API keys on Augmend.com allow developers to authenticate and interact with Augmend's APIs securely. Each API key is unique and provides access based on the permissions assigned to it.

## Perquisite
Create an Augmend account [here](https://augmend.com/signin). 

## Viewing API Keys
Navigate to the API Keys section in [your account settings](https://augmend.com/settings) (https://augmend.com/settings). The API Keys Table will display entries for all your existing non-expired API keys along with their descriptions. Note that the actual keys are not visible, only the creation date, expiration date and description.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/956a5dd1-2fe6-4e2e-9d28-6efce1cba788">

### Not finding a key?
Expired keys are removed automatically.

## Creating an API Key

1. Click the "Create" button to open the Create API Key Modal.
1. Provide a description for the new API key (or use the default created).
    <img width="700" alt="image" src="https://github.com/user-attachments/assets/31611624-f0c7-4648-889c-57ae1097f203">
1. Submit the form to generate a new API key.
1. The new API key will be displayed in the Show API Key Modal. Make sure to copy and save your API key in a secure location as it will not be shown again.
    <img width="700" alt="image" src="https://github.com/user-attachments/assets/196db5d1-c81e-4fff-8c95-23b09213f17d">

    ### ⚠️ Important: Your API Key will only be visible this one time, copy it to your clipboard and use it the application requesting permissions (e.g. Zapier, or [Video Upload API](https://github.com/AugmendTech/augmend-dev-docs/wiki/Video-Upload-API)). Once the modal is closed you will not be able to view the key again.

## Deleting API Keys

1. From the API Keys Table, select the API keys you wish to delete.
1. Click the "Delete Selected" button to remove the selected API keys.
   
    <img width="700" alt="image" src="https://github.com/user-attachments/assets/da4b566e-324b-4900-ba6f-e6be2c9939f5">
1. A confirmation dialog will appear. Confirm the deletion to proceed.

    <img width="500" alt="image" src="https://github.com/user-attachments/assets/513fcd6f-c62c-4173-ad96-af2ed22c9c9d">

## Security Considerations

- Treat your API keys as sensitive information. Do not share them publicly or with unauthorized individuals.
- Regularly review and prune unnecessary or unused API keys to minimize security risks.
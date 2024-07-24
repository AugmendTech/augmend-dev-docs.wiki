If you use Zapier workflows we offer a no code alternative as well.

<img width="600" alt="Example Zap" src="https://github.com/user-attachments/assets/ee7835e5-2417-4c3f-8966-f6a088544a52">

Any video file can be uploaded to Augmend, and the easiest way to get videos into Zapier for testing is by watching a Google Drive or Dropbox folder for new files.


***

0. Perquisite: Create an Augmend account [here](https://augmend.com/signin). 

1. First you will need a [Zapier account](https://zapier.com/page/welcome-start/) and after use the following link to add the Augmend Zap, which is currently in [private beta](https://help.zapier.com/hc/en-us/articles/8496312360461-Use-private-apps-with-Zapier): 

    https://zapier.com/developer/public-invite/207594/45e97af2537ee7d90d2a844005357d64/

2. When adding the Augmend step in Zapier, you’ll need to provide an API key, which can be created at https://augmend.com/settings, by following [these instructions](https://github.com/AugmendTech/augmend-dev-docs/wiki/Manage-API-Keys). 

    Augment currently only supports actions and has no triggers, so first setup a trigger that will provide a video file (or start with one of our templates), then when adding an action search for “Augmend” in the app list.

    <img width="600" alt="Finding Augmend Zap in App List" src="https://github.com/user-attachments/assets/0fc78b63-6d2e-4e9e-a0f2-83f7a955cdbf">


3. Next configure the Augmend action, for the event choose “Upload Video”


    <img width="600" alt="Setting Augmend Zap Event to Upload Video" src="https://github.com/user-attachments/assets/1a5d475e-714a-4462-a43b-19b1e22191e0">


4. Next create a new connection under the Account tab, this is where you will paste your API Key created by following instructions here: https://github.com/AugmendTech/augmend-dev-docs/wiki/Manage-API-Keys

    <img width="600" alt="Adding API Key to Augmend Zap" src="https://github.com/user-attachments/assets/1bfba485-6072-4980-a260-00879ae7c0a3">

5. Once authentication is configured, you can set up the [file upload](https://help.zapier.com/hc/en-us/articles/8496288813453-Send-files-in-Zaps). The “Video Name” field will be used as the initial name for the video on Augmend, but a new title will be generated once the video has been fully processed.

    <img width="600" alt="Configuring Title and Video File Source" src="https://github.com/user-attachments/assets/10599d35-5dc5-4316-84ed-6d6d6633d8d6">

6. When the video is done processing, a callback will occur back to Zapier and your Zap will continue processing. The output of the Augmend step will include a generated title, chapter list, synopsis, and full markdown summaries of the video. You can use these fields to consume the video analysis in different ways, such as by using the title and markdown to generate a blog post.

    <img width="600" alt="Example Data Output from Augmend Zap" src="https://github.com/user-attachments/assets/e65c6478-5515-43e2-b16c-f48560e47a14">

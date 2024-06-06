_Please note Custom Flow (1.0) Scan feature has been removed since 0.10.0.  Please see [Custom Flow 2.0](https://github.com/GovTechSG/purple-a11y-desktop/wiki/How%E2%80%90to-Run-a-Custom-Flow-2.0-Scan)._

We will be going through steps to run a post-login accessibility scan on a digital service with Singpass login.

## About Custom Flow
1. It allow users to record and replay mouse clicks and keyboard input. On replay, accessibility scan is triggered on each page and action.
1. It supports multiple forms of logins, including username & password, and QR code login (e.g. waits for user to complete a Singpass login).
1. You can also run scans on sites with Single Page Architecture (e.g. website loads dynamic content, or page URL does not change).

## Tips before you begin
1. Identify the URL that contains a link / button that trigger a login page.
1. Test the flow with regular browser.
1. Get ready credentials (e.g. Singpass QR or username/password).  Multiple accounts for actions that are restricted to one submission.
1. Prepare documents that need to be uploaded.

## Steps to run

### 1. Choose Custom Flow
- Launch Purple A11y Desktop and enter the starting page URL to scan.
- Select "Advanced scan options" and choose "Custom flow" scan type.
- You may customise other options such as to include / exclude screenshots in the report, etc.
- Click Scan button.

![Animated Gif for Step 1 Choose Custom Flow](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/8bab9a31-fa0a-4bea-8e52-19ffe95a6379)

### 2. Start Custom Flow Recording
- Read the instructions on the screen and answer Yes/No accordingly.
- You may include file attachments in the designated folder by clicking the folder path link.  

![Screenshot of Purple HATS Custom Flow with folder link](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/0241ffb3-0432-465a-86ea-e258e7616b5b)

- Click Next step, then Start Recording button.

![Animated Gif for Step 2 Start Recording](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/e509d91e-85dc-4ed0-a6fe-d729ff3f7646)

### 3. Record Custom Flow Steps
- In a few moments a new browser will open automatically.
- Navigate your site as though you are a user.
- Notice how the elements are highlighted in red as your hover over them.
- You may use left-click, right-click and keyboard inputs to record your steps.
- If you are using a Singpass authentication, scan your QR code or enter your username and password at the Singpass login page.

![Animated Gif for Step 3 Record Steps](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/816db5d5-73b6-4c40-94d8-cd8ac7b88718)

### 4. Close Browser When Done Recording
- If your website has authentication, remember to Logout. Singpass login may fail the next time you try to login, if session is not expired properly.
- Close the web browser when you are done all necessary steps in your flow.
- In a few moments, the indicator in Purple A11y Desktop app will update to "Done" status.
- A Start Replaying button will then appear and wait for you to replay the custom flow.

![Animated Gif for Step 4 Close Browser](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/4e89d677-db88-47ce-a18c-924184cfe1be)

### 5. Start Replaying Steps
- Prepare to re-login to your digital service.
- When ready, click Start Replaying button.
- A new browser will open and start to replay the click and keyboard actions you have recorded.
- At the same time, Purple HATS will conduct an accessibility scan of each page.
- If you are using a Singpass authentication, scan your QR code or enter your username and password at the Singpass login page.
- In a few moments, the indicator in Purple A11y Desktop app will update to "Done" status.

![Animated Gif for Step 5 Click Replay And Complete Replay](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/2499d237-4354-4f5c-a157-b569969a1962)

#### Troubleshooting Errors
If you encounter the following error "Something went wrong! Please try again." screen, click Replay to try the replay step again.
Some examples that trigger the error screen include:
- The Singpass or other login was not completed successfully. Try to Replay step again.
- Steps are not identical on record versus replay step. For example, a user can only sign up for the account once. You may wish to run the replay step with a different user account to ensure the same flow is replicable.

![Screenshot of Custom Flow error screen Something went wrong! Please try again.](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/b2872b1b-4805-4537-8b82-7cfb989e972d)

### 6. Enter a Custom Flow Label
- Enter a meaningful text to help you identify the flow you have recorded.
- Click Generate Report when you are ready.
- View the Purple HATS Report.

![Animated Gif for Step 6 Add Custom Flow Label](https://github.com/GovTechSG/purple-a11y-desktop/assets/2021525/710be416-8eec-4471-a503-bd5e14935a7f)

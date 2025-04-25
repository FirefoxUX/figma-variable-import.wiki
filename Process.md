The variable update script runs automatically once a week (Tuesday at 4 PM UTC) and executes all jobs without applying changes.

When you get notified that the update script detected changes, these are the steps to apply them:

1. **Review changes** <br/>
You can click "Detailed summary" in the Slack message or look at the last Github action run directly to get a detailed summary of the changes the script would apply for each job.

2.  **Create branch** <br/>
    Open the appropriate file for each job and create a new branch.\
You don't have to create a branch, but once the changes are applied, the only way to revert the changes is through the file version history in Figma.
      - For _"Central tokens to desktop styles"_ open [Desktop Styles](https://www.figma.com/design/oG6dMs0tS4Vlw1viTQ4CRh/Desktop-Styles)
      - For _"Import color palette to Firefox Colors"_ open [Firefox Colors](https://www.figma.com/design/DyIIHvRgqt2EXfAVn1gV9c/Firefox-Colors)
      - For _"Update Android M3 modes"_ open [Android Components (2025)](https://www.figma.com/design/MjufE1X5fvkxZ0YneX4kRd/Android-Components--2025-)

3.  **Copy URL of branch** <br/>
In the new branch, click "Share" and then "Copy link".

4.  **Apply changes to branch** <br/>
    Go to the appropriate action in Github, clic "Run workflow", paste the copied URL and then click "Run workflow". Wait for the workflow to finish successfully. You can also check "Do not apply changes" if you want to perform another dry run on the given file.
      - [Central tokens to desktop styles](https://github.com/FirefoxUX/figma-variable-import/actions/workflows/apply-desktop-styles.yaml)
      - [Import color palette to Firefox Colors](https://github.com/FirefoxUX/figma-variable-import/actions/workflows/apply-firefox-colors.yaml)
      - [Update Android M3 modes ](https://github.com/FirefoxUX/figma-variable-import/actions/workflows/apply-android-modes.yaml)

>[!TIP]
> Example on how to run the workflow<br/>
> <img alt="Screenshot of the 'run workflow' UI" src="https://github.com/user-attachments/assets/36f4f7c7-5e15-454c-ad0f-ec97c7ef75a7" width="500">

5. **Request review** <br/>
Potentially request a review from someone else on the team in the Figma branch.

6. **Merge branch** <br/>
Finally, merge the branch into the main files!
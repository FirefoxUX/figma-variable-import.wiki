The update script checks once a week if new changes can be applied to the "Desktop Styles" file.

When you get notified that the update script detected changes, these are the steps to apply the changes:

1. **Review changes** <br/>
You can click on "Detailed summary" in the Slack message or look at the last Github action run directly to get a detailed summary of the changes the script would apply.

2. **Create branch** <br/>
Open the "Desktop Styles" file and create a new branch

3. **Copy URL of branch** <br/>
In the new branch, click on "Share" and then "Copy link"

4. **Apply changes to branch** <br/>
Go the the [Variable Import Check (apply to file) ](https://github.com/FirefoxUX/figma-variable-import/actions/workflows/apply-import.yaml) action, click on "Run workflow", paste the copied URL and then click on "Run workflow". Wait for the workflow to finish successfully.

> [!TIP]
> <img alt="Screenshot of the 'run workflow' UI" src="https://github.com/user-attachments/assets/36f4f7c7-5e15-454c-ad0f-ec97c7ef75a7" width="500" />

5. **Request review** <br/>
Potentially request review from someone else on the team.

6. **Merge branch** <br/>
Finally merge the branch into the main "Desktop Styles" files!
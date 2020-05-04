*macOS scripts need to be executable to run.*

### Before you begin
* If needed, download a macOS script that you want to run.
### Procedure
1. Open the **Terminal** by doing the following:
    1. Press **Cmd** and **Space**.
    1. Enter `terminal.app`
    1. Press **Enter**.
1. At the prompt, enter `chmod 755 *<script_filepath>*`
**Where:** *<script_filepath>* is the path to the script that you want to make executable.
**Example:** `chmod 755 /users/*<your_user_name>*/Downloads/ModestHost`

### Next steps
1. To run the script, double-click the script that you made executable.
1. Accept every security prompt.

### Troubleshooting
1. If the script still does not run, at the prompt, enter `xattr -rc <script_filepath>`
**Where:** *<script_filepath>* is the path to the script that you want to make executable.
2. Double-click the script.
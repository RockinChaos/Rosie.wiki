A **role button** lets members add or remove roles themselves, such as `Announcements`, `Game Nights`, or an interest group.

## Use a role button

Click the button on your server's panel. Rosie sends a private response showing the result.

For a button with several roles, Rosie adds any you are missing. Once you have all its roles, clicking again removes them. Wait for the result before clicking again.

## Create a role button

1. Open **/setup > Reactables > Roles > Create**.
2. In **Role Button**, set its label, emoji, color, and **Assigned Roles**.
3. Optionally choose an **Activity Channel** for role-change logs.
4. Customize the messages members see when roles are added or removed.
5. Use the plus and minus preview buttons to check both messages.
6. Save with the **green checkmark button**.

Rosie needs **Manage Roles**, and its role must be above the roles it assigns. Role buttons block roles with **Administrator**. Avoid using self-service buttons for staff or other powerful roles.

The saved button is ready to be added to a [panel](https://github.com/RockinChaos/Rosie/wiki/Panels).

## If a role does not change

An administrator should check **/setup > Config > Permissions > Role Buttons**, the assigned roles, and Rosie's position in the role list. Discord-controlled roles cannot be assigned this way.

If Rosie reports an incomplete result, check your actual roles before retrying. Some changes may have succeeded.
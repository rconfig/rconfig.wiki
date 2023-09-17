# How to Reset a User's Password Using Laravel Tinker

In Laravel, you can reset a user's password using the `Tinker` command-line tool. This can be helpful if a user has forgotten their password or needs to have it reset for any other reason. Laravel Tinker allows you to interact with your application's models and database from the command line, making it a powerful tool for performing various tasks, including resetting passwords. Here's a step-by-step guide on how to reset a user's password using Laravel Tinker:

## Prerequisites

Before proceeding, ensure you have the following prerequisites:

- A Laravel project set up.
- Laravel Tinker installed.

## Steps to Reset a User's Password Using Laravel Tinker

1. **Open Your Terminal**: Open your terminal or command prompt.

2. **Navigate to Your Laravel Project**: Use the `cd` command to navigate to the root directory of your Laravel project:

   ```bash
   cd /var/www/html/rconfig
   ```
3. **Access Tinker**: Enter the following command to enter the Tinker environment:

   ```bash
   php artisan tinker
   ```

4. Retrieve the User: You need to fetch the user with the specified email address. In this case, replace "example@email.com" with the user's actual email address:

   ```bash
   $user = App\User::where('email', 'example@email.com')->first();
   ```

5. Generate a Hashed Password: Laravel stores passwords in a hashed format for security. To generate a new hashed password, you can use the bcrypt() function. Replace "newpassword123" with the desired new password:

   ```bash
   $newPassword = bcrypt('newpassword123');
   ```

6. Update the User's Password: Now, you can update the user's password attribute with the new hashed password:

    ```bash
   $user->password = $newPassword;
   ```

7. Save the User: Save the user's record with the updated password:

    ```bash
   $user->save();
   ```

8. Exit Tinker: You can now exit the Tinker environment:


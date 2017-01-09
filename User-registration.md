_At the moment, we are fighting some problems regarding our "single sign on" strategy. We are working on a solution and apologize for the complicated registration process and any inconveniences._

Open http://master.project-hobbit.eu and click on `Register` located on the right hand side.
**Please note** that your user name should be the first part of your mail address. If your mail address is `max.power@example.org` you should use `max.power` as user name.

After the registration you are forwarded to the graphical user interface of the platform. Please open a second browser tab and open http://git.project-hobbit.eu. This Gitlab instance is used to host the data, i.e., the benchmarks and benchmarked systems. Beneath the login, you will find a `keycloak` button. Clicking on the button will automatically create a user account in our git based on the informations that you provided during the first registration. 
~~**Important:** directly after the login, you should click on the symbol of your account in the upper right corner and go to `Profile Settings` and click on `Passwords` in the middle of the upper menu. Please set a password to make sure that you can access our git instance even if the single sign on is not working as expected.~~

If you are participating in a challenge as a team, it is sufficient to have one single account for the participating team. The platform does not support the groups/teams with multiple accounts, i.e., it won't be possible to share system images among the accounts.

### Known issues

* ~~Issue: If you miss to set a password during the first time you log in to git, you might not be able to log in again (Error message 422). Solution: You will have to write a mail to `roeder@informatik.uni-leipzig.de` to get a password for git.~~
* Issue: After a login to gitlab, you get the error message 422. Solution: You will have to write a mail to `roeder@informatik.uni-leipzig.de`.
* Issue: If you are using the platform (http://master.project-hobbit.eu) and your session expires because of inactivity, the gui might get stuck. Solution: Please reload the complete page to be redirected to the login screen.
* Issue: If you are logged in to the platform and you used the single sign on button to be logged in to our git, you can not log out from git. Solution: log out from the platform. After that, the log out from git should work.
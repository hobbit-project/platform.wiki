Please open http://master.project-hobbit.eu and click on `Register` located on the right hand side.
**Please note** that your user name should be the first part of your mail address. If your mail address is `max.power@example.org` you should use `max.power` as user name.

After the registration you are forwarded to the graphical user interface of the platform. Please open a second browser tab and open http://git.project-hobbit.eu. This Gitlab instance is used to host the data, i.e., the benchmarks and benchmarked systems.
Note that for uploading data into the git project you can either set a password and connect via HTTPS or add an SSH key. Both can be done via `Profile Settings` in the upper right corner of the Gitlab UI. **Please note** it if you add a password in Gitlab got using HTTPS, you should reuse the same password as for the registration since otherwise it will be confusing when you have to use which password. However, adding or editing a `*.ttl` file can be done using the user interface of Gitlab as well.

If you are participating in a challenge as a team, it is sufficient to have one single account for the participating team. The platform does not support the groups/teams with multiple accounts, i.e., it won't be possible to share system images among the accounts.

### Known issues

* Issue: After a login to gitlab, you get the error message 422. Solution: You will have to write a mail to `roeder@informatik.uni-leipzig.de`.
* Issue: If you are using the platform (http://master.project-hobbit.eu) and your session expires because of inactivity (for several hours), the gui might get stuck. Solution: Please reload the complete page to be redirected to the login screen.
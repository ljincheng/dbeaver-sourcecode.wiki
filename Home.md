1、Open main menu Help -> Install New Software

2、Copy http://dbeaver.io/eclipse-repo/ into "Work with" field and press enter

3、Check all plugins and finish the installation process:

![](https://github.com/dbeaver/dbeaver/wiki/images/development/eclipse/dbv_repo.png)

4、Do the same for http://eclipse-color-theme.github.com/update

5、Restart Eclipse

6、Choose "General->Existing Maven Projects".

7、Select DBeaver checkout directory. Check all plugins and features Eclipse will find and finish the wizard.

8、If some modules build will fail (they will be marked with red cross) - update Maven project

![](https://github.com/dbeaver/dbeaver/wiki/images/development/eclipse/eclipse-maven-update.png)

9、Click on Debug icon in the main toolbar->Debug configurations.

10、Choose DBeaver.product and click Debug button

![](https://github.com/dbeaver/dbeaver/wiki/images/development/eclipse/debug-dialog.png)

If product won't start with No application id has been found error try this workaround:

 What you need to do is go to your Run Configurations (Run -> Run Configurations). Select the Plug-ins tab and then hit "Add Required Plug-ins". Apply, then Run, and it should work now.
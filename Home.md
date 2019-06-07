CREATE A WEB APPLICATION WITH RUBY ON RAILS
as prerequisites you need to have installed ruby. Here I will leave the link for you to download http://railsinstaller.org/en 
![1](https://user-images.githubusercontent.com/51175101/59076176-555cd880-889a-11e9-80f6-96b3b1bbda67.png)
 in my case, use version 2.3.3 for Windows

we will proceed to open our IDE in this occasion to use visual studio code

1.	Open visual studio code or the IDE with which you will work
![2](https://user-images.githubusercontent.com/51175101/59076244-aa005380-889a-11e9-8c7f-76dd829c391e.png) 
2.	In visual studio code we open a new terminal. we go to the menu bar we give in Terminal then in new terminal or with the shortcut of Ctrl + shift + ñ. if you use another IDE, open a command console either powershell or cmd. 
![3](https://user-images.githubusercontent.com/51175101/59076578-6f97b600-889c-11e9-9793-6458a953d163.png)

3.	in the window of the terminal go to the folder where you will create your project in my case in D:\frameworks. for this we will use the command cd D:/frameworks
 ![4](https://user-images.githubusercontent.com/51175101/59076593-8938fd80-889c-11e9-9e1a-4c682b0b84a0.png)

4.	para crear nuestro proyecto utilizamos el siguiente comando en nuestra terminal rails new my_first_application
 ![5](https://user-images.githubusercontent.com/51175101/59076611-a8d02600-889c-11e9-9aa3-782fc830257f.png)

5.	When you have finished installing the application you should show something like this:
 ![6](https://user-images.githubusercontent.com/51175101/59076654-d4531080-889c-11e9-978f-850f226af0a7.png)

In this case, it indicates that the application was created but that we have problems with the gem of sqlite3 which is the default database for rails.

6.	At the moment we are going to deactivate the gem sqllite3 and to execute the command bundle install in the terminal to install all the gems.

In visual studio code first of all we must open the folder of the application that we just created. 

choose the option of Open folder or with the shortcut Ctrl+k+o 

We look for our project folder according to the route that I keep it, we select it and we give it in the option to select folder
 ![7](https://user-images.githubusercontent.com/51175101/59076698-05334580-889d-11e9-80dc-490deb2574a8.png)

will show us something like this
 ![8](https://user-images.githubusercontent.com/51175101/59076790-7246db00-889d-11e9-8cad-ac6af7fcb971.png)
now we open the Gemfile file and comment on line 12 that corresponds to the gem of sqllite3
 ![9](https://user-images.githubusercontent.com/51175101/59076808-88549b80-889d-11e9-9028-f4082d0e6d1a.png)

It should look like this
 ![10](https://user-images.githubusercontent.com/51175101/59076867-c05bde80-889d-11e9-8fa7-c7ca7f5d537a.png)

we give in saving or with the shortcut of Ctrl + s and execute the command bundle install in the terminal, do not forget that the commands that you are going to execute must be done in the route where the project was created
 ![11](https://user-images.githubusercontent.com/51175101/59076876-d073be00-889d-11e9-96bc-d18edfba9fe5.png)
![12](https://user-images.githubusercontent.com/51175101/59076883-e5e8e800-889d-11e9-8497-e4fb9d5a8588.png)

 
if you get this we will proceed to comment the line 40 of the Gemfile corresponding to the gem of capybara (do not forget to save changes) and execute the command of bundle install again.

at the end it should show up like this
 ![13](https://user-images.githubusercontent.com/51175101/59076895-f39e6d80-889d-11e9-8357-4894bcb34d11.png)
When executing the bundle install command all the gems that are in the gemfile file will have been installed except sqllite3 and capybara that were commented

We must re-enter the Gemfile file and re-comment the line referring to sqllite3 like this: 
 ![14](https://user-images.githubusercontent.com/51175101/59076963-437d3480-889e-11e9-94f7-952a3a020cf1.png)
We are ready to execute our application in white, in the terminal we enter the folder bin (cd bin) and execute the command rails server
 ![15](https://user-images.githubusercontent.com/51175101/59076984-58f25e80-889e-11e9-884a-419fc5f0dffd.png)
If everything is correct, it should show you this way.
 ![16](https://user-images.githubusercontent.com/51175101/59077001-6c052e80-889e-11e9-9d40-6c040fa1601c.png)

Enter the following url http://localhost:3000 in a browser should show something like the following.
 ![17](https://user-images.githubusercontent.com/51175101/59077038-8d661a80-889e-11e9-8aa9-e99380e47b7a.png)

This means that your application is working and ready to work.

7.	we will work with the sqllite3 database, then we must install the rails dev kit in order to download sqllite and compile it in our pc.
 	we enter the following url: https://rubyinstaller.org/downloads/
  ![18](https://user-images.githubusercontent.com/51175101/59077096-b8506e80-889e-11e9-99a2-6f22155b9831.png)

We select the one that appears in the red box of the image
![19](https://user-images.githubusercontent.com/51175101/59077195-1b420580-889f-11e9-9588-8dcf66de8e0e.png)

Once downloaded, close visual studio and install the devkit with the default options.
![20](https://user-images.githubusercontent.com/51175101/59077434-319c9100-88a0-11e9-9d51-12ca7c999985.png)

![21](https://user-images.githubusercontent.com/51175101/59077449-4416ca80-88a0-11e9-96ab-cb2f3c25e22b.png)

![23](https://user-images.githubusercontent.com/51175101/59077467-5b55b800-88a0-11e9-89a0-4f33dd09ff75.png)

In this window you press option 1 and then enter option 2

![22](https://user-images.githubusercontent.com/51175101/59077489-6e688800-88a0-11e9-8ef7-8a1a1df9d6db.png)
 
When the installation is finished, the window can be closed

Having installed the devkit will have changed an environment variable in the operating system that we must later adjust, see how it was:

Enter to this computer (My pc) then you give right click properties
 ![23](https://user-images.githubusercontent.com/51175101/59077915-424e0680-88a2-11e9-82bd-8b396c826e37.png)

will show you something like that
![24](https://user-images.githubusercontent.com/51175101/59078232-c81e8180-88a3-11e9-806d-29695393d91d.png)

we go to advanced configuration of the system then to variables of environment we select pathy finally in edit 
![25](https://user-images.githubusercontent.com/51175101/59078266-ec7a5e00-88a3-11e9-88a9-9dbb5222dc7c.png)
![26](https://user-images.githubusercontent.com/51175101/59078282-0320b500-88a4-11e9-930a-1c15f6566952.png)

As you can see, the devkit folder (C:\Ruby25-x64\bin) is first in priority with respect to the folder of the rails that we had installed before (C:\RailsInstaller\Ruby2.3.3\bin) that means that the operating system will first search for the executables in the folder in the devkit and then in the rails folder.

Remember that the purpose of having downloaded the devkit is only to download the sqllite and compile it in our machine to use it in our project so later we will change that priority.

You can click on cancel in the windows to close them.

In case it shows you this way, you must select (C: \ Ruby25-x64 \ bin) and give it the option to upload.
![27](https://user-images.githubusercontent.com/51175101/59078322-382d0780-88a4-11e9-9928-3196397b9626.png)

it should be like this

 ![28](https://user-images.githubusercontent.com/51175101/59078341-4a0eaa80-88a4-11e9-9f9c-b81105f7b5bd.png)

Once this is done, you are given the option to accept.

8.	We are ready to download sqlite and compile it on our machine, open a command console (cmd)
 ![29](https://user-images.githubusercontent.com/51175101/59078938-036e7f80-88a7-11e9-89c0-35fba068e873.png)

go to the path where you save your project and execute the following command ridk exec pacman -S mingw-w64-x86_64-dlfcn

I will ask you if you want to continue, tell her that S
![30](https://user-images.githubusercontent.com/51175101/59078964-226d1180-88a7-11e9-922e-5ace06c5194f.png)

 
If everything went well you should have left 100% for all tasks.

You can now close the command console

9.	Enter the visual studio code and make sure you are located in the project folder
![31](https://user-images.githubusercontent.com/51175101/59079009-6bbd6100-88a7-11e9-91a6-6c21da435e75.png)

 
Let's run the following command in the terminal to add the gem of sqllite 3: gem install sqlite3 -v 1.4.0

It should show like this
 ![32](https://user-images.githubusercontent.com/51175101/59079031-7d9f0400-88a7-11e9-9e1e-549e06e66695.png)

So far we have installed the gem of sqllite3 in our project. We are going to prove that it continues to work correctly, for that it closes visual studio code. We are going to change the execution order of the environment variables:

Enter to this computer (My pc) then you give right click properties
  ![23](https://user-images.githubusercontent.com/51175101/59077915-424e0680-88a2-11e9-82bd-8b396c826e37.png)

will show you something like that
 ![24](https://user-images.githubusercontent.com/51175101/59078232-c81e8180-88a3-11e9-806d-29695393d91d.png)

we go to advanced configuration of the system then to variables of environment we select pathy finally in edit 
![25](https://user-images.githubusercontent.com/51175101/59078266-ec7a5e00-88a3-11e9-88a9-9dbb5222dc7c.png)
We are going to change the order of the execution of the environment variables, select the variable of the path of the lanes (C:\RailsInstaller\Ruby2.3.3\bin) and click on the upload button to locate it before the kit variable (C:\Ruby25-x64\bin)
 ![33](https://user-images.githubusercontent.com/51175101/59079135-dbcbe700-88a7-11e9-80b1-c5a23a10321f.png)

It should look like this:
![34](https://user-images.githubusercontent.com/51175101/59083004-33278280-88bb-11e9-9620-4ecc364ab7a3.png)


Click on accept in all windows and reopen visual studio code.
![35](https://user-images.githubusercontent.com/51175101/59083049-5c481300-88bb-11e9-9a64-a020bc1d1425.png)
 
Being in the project route let's run the server again   cd bin   after rails server
![36](https://user-images.githubusercontent.com/51175101/59083065-7255d380-88bb-11e9-8d5d-82ffd3064e43.png)
 
If everything went well the server had to have started and is listening by port 3000
![37](https://user-images.githubusercontent.com/51175101/59083081-7f72c280-88bb-11e9-918b-e3d1e5528581.png)

If you have this page in the browser it is because the installation and configuration of the sqllite gem was successful.
 
You can stop the server by pressing Ctrl + c

10.	let's use the mvc pattern we should start by creating the model Let's create a model called user with the fields name, age, phone, email, city. For that we are going to execute the following command (the model must be named in singular and in English so that rails can pluralize it when creating the table in the database).

rails generate model user name:string phone:string email:string 

if everything went well it should show up like this
![38](https://user-images.githubusercontent.com/51175101/59083129-aaf5ad00-88bb-11e9-993f-df003ba0c188.png)

With this we have created a migration in the db/migrate folder of the project:
 ![39](https://user-images.githubusercontent.com/51175101/59083161-dbd5e200-88bb-11e9-91c7-ebc13db29d09.png)

We are going to make the migration effective by executing the following command

rake db: migrate

The output should be:
 ![40](https://user-images.githubusercontent.com/51175101/59083182-f60fc000-88bb-11e9-8a68-52bffe7219e5.png)

We will confirm if the migration was successful.

we go to the app folder then to the models folder and we will find our user model
 ![41](https://user-images.githubusercontent.com/51175101/59083202-07f16300-88bc-11e9-90a1-1d6fb9640392.png)

With this we have already created our first and additional table we have our model

Rails created us the user.rb class within the app / models folder that corresponds to our model and although it seems to be empty when using applicationrecord (inherits from that class) is associated with our users table (eye the table was created in plural, although we have created our model in the singular) that we previously created

11.	we are going to create a controller that allows us to obtain the data of the User model and show them in a view.

To add a driver we execute the following command in the terminal:

rails generate controller Usuarios index

in this case Usuarios: is the name of the controller index is the name of the action therefore a view called index should be created.

If everything went well the output should be.

When executing the command in the controllers folder we will find a new controller and a new view.
 ![42](https://user-images.githubusercontent.com/51175101/59083224-26575e80-88bc-11e9-848e-0398fd2bf21a.png)

We are going to program our controller to add, modify, delete and bring all the records of the model to paint them in the view.

12.	 let's program our methods in the controller
 ![43](https://user-images.githubusercontent.com/51175101/59083252-4129d300-88bc-11e9-8d2e-23cb172aa7d1.png)

13.	We are going to program our view so that it can process all the rows sent by the controller using the @user variable

Open the index.html.erb view

It must be like this

 ![44](https://user-images.githubusercontent.com/51175101/59083264-543ca300-88bc-11e9-999b-ad28d8d45455.png)

We are going to program in such a way that it implements a cycle that iterates over the registers of the @user variable
the view should look like this.

![45](https://user-images.githubusercontent.com/51175101/59083275-63bbec00-88bc-11e9-8b67-51788123430b.png)

14.	Restart the server open the terminal with the command cd bin and then with the command rails server

![46](https://user-images.githubusercontent.com/51175101/59083304-7c2c0680-88bc-11e9-8098-0ce5b2335ace.png)
 
Enter in a browser to the url: http://localhost:3000/users/index

You should be able to look at a browser as well as the following image

 ![47](https://user-images.githubusercontent.com/51175101/59083323-8d751300-88bc-11e9-895c-3c15d81ddf75.png)

As we do not have any data in the database, the table appears empty.

You can stop the server by pressing Ctrl + c

to add a new record we must create a new view called new since it must be equal to the controller method. 

we go to the folder views in the folder of users we give right click and select new file
 
![48](https://user-images.githubusercontent.com/51175101/59083354-a4b40080-88bc-11e9-9dbb-62b486d2f32a.png)

now you must name it as new.html.erb

![49](https://user-images.githubusercontent.com/51175101/59083361-af6e9580-88bc-11e9-8926-04329b34d880.png)
 
finally we program the view to add a new record and also we will reuse it to edit.
the view should look like this.

 ![50](https://user-images.githubusercontent.com/51175101/59083383-c614ec80-88bc-11e9-8c96-4bd3b305405d.png)

finally we must update the routes of our project.

we go to the config folder and open the routes file.

the routes should stay like this:
 
![51](https://user-images.githubusercontent.com/51175101/59083404-df1d9d80-88bc-11e9-93da-024b68d0a743.png)

15.	Restart the server open the terminal with the command cd bin and then with the command rails server

Enter in a browser to the url: http://localhost:3000/users/index

we give in the add link to add a new record. 

 ![52](https://user-images.githubusercontent.com/51175101/59083429-f65c8b00-88bc-11e9-908a-b123ad53b3d0.png)

Our registration form will appear.

Fill in the fields and click on the add button to add it.
 
![53](https://user-images.githubusercontent.com/51175101/59083445-08d6c480-88bd-11e9-809f-6057f8173420.png)

redirects automatically to the index and will show us the data that we just registered.
 
![54](https://user-images.githubusercontent.com/51175101/59083476-2441cf80-88bd-11e9-9744-43c6b86b0dc8.png)

Add another record with false data to edit them.
 
![55](https://user-images.githubusercontent.com/51175101/59083494-33288200-88bd-11e9-9a4f-cab05a2604e2.png)

now we give in the edit link to edit the fields.

 ![56](https://user-images.githubusercontent.com/51175101/59083549-6ff47900-88bd-11e9-8135-61eee189e197.png)

It will show us our form but with the fields that we previously registered.

 ![57](https://user-images.githubusercontent.com/51175101/59083620-b518ab00-88bd-11e9-8ed4-584193773588.png)

edit the fields and we give in the update button.
 
![58](https://user-images.githubusercontent.com/51175101/59083640-c366c700-88bd-11e9-842b-1e6312f56c8a.png)

If everything is fine, it redirects us to the index showing the updated data
 
![59](https://user-images.githubusercontent.com/51175101/59083663-d9748780-88bd-11e9-84c2-bc35f52d12c0.png)

and to finish our project we give in the link of delete and automatically we will delete the record.

 ![60](https://user-images.githubusercontent.com/51175101/59083682-eabd9400-88bd-11e9-8186-701e6670861e.png)

If everything works correctly you should automatically delete it and show the existing records

![61](https://user-images.githubusercontent.com/51175101/59083693-f9a44680-88bd-11e9-9dbf-0c71d38af3b4.png)
 


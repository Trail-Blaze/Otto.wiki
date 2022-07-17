# Migrating Your InstallList Over to the New Format (v2)

Migrating is easy, and only requires a few steps. 

> **Note** that if you choose to not migrate, your installs will not show up in Blaze until you choose to do so.

1. To start the migration process manually, first open up the Blaze launcher.
2. Next, open the `Boot` page.

![image](https://user-images.githubusercontent.com/34188635/172258541-89781e83-7602-4e6b-ac8b-1483792cf7e5.png)

3. Click on this link in the announcements pane. ![image](https://user-images.githubusercontent.com/34188635/172259950-b4ff3826-71f6-4172-80b8-3079804feaa7.png)
 
This should open up an editor for the file. 

If instead the Windows **App Picker** opens up, choose **Notepad** under **Other Options** (you might need to click on **More Options**) and click on **OK**

![image](https://user-images.githubusercontent.com/34188635/172258467-4e1ff2f1-2242-463a-b3a5-c6facb7df4c6.png)

4. A file should now open and look similar to such.

![image](https://user-images.githubusercontent.com/34188635/172258782-b18fe10e-6398-47c6-9b77-313e5c4652d5.png)

5. In order to migrate your file to the V2 spec, you will need to delete the following contents.

The line containing `InstallList` (in quotes)
![image](https://user-images.githubusercontent.com/34188635/172258957-12b9e0a7-f823-4487-bf91-494d6b087a8f.png)

The **LAST** parenthesis in the file (scroll down all the way)
![image](https://user-images.githubusercontent.com/34188635/172259105-f0a5a05a-e7c2-4b5e-aadc-bcd6eab1f538.png)

Then, delete **ALL** numbers along with their colons
![image](https://user-images.githubusercontent.com/34188635/172259266-bc55a925-a1d8-46ba-8ea9-42aba5ea8db2.png)

6. **FINALLY**, change the first and last line of the file from a parenthesis to a square bracket.

First line from parenthesis
![image](https://user-images.githubusercontent.com/34188635/172260827-5b5051b9-b5c4-420c-b00a-e2718aab8252.png)

to square bracket 
![image](https://user-images.githubusercontent.com/34188635/172260905-be69a170-ee19-495b-b818-9318705ab27a.png)

Last line from parenthesis 
![image](https://user-images.githubusercontent.com/34188635/172260970-2ecc04b8-3424-496f-9b4c-0f0825606202.png)

to square bracket 
![image](https://user-images.githubusercontent.com/34188635/172261003-96db7a7f-b1c9-4c58-a126-e5b540b33b7a.png)


### And you're done! Hit save and you can now reload Blaze and everything should work as it should.
### _(You can ignore the notice that still may show up)_

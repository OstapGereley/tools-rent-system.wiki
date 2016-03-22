0. Make sure you are using Windows operating system and have MS Visual Studio 2015 and Microsoft Sql Server 2014.
You can download VS2015 Community Edition from [here](https://go.microsoft.com/fwlink/?LinkId=691978&clcid=0x419) and Sql Server Express from [here](https://www.microsoft.com/en-US/download/details.aspx?id=42299) (choose SQLEXPRADV versions).
1. Download latest build from Code page
2. Open solution in MS Visual Studio
3. On your right you can see Solution Explorer and ToolsRentSystem.Database folder with 3 files
4. In Sql Server create new Database (recomended name ToolsRentDatabase)
5. If you chose recomended name, just copy-pase DatabaseCreationScript and DatabaseCreationStoredProcedure into Sql Server and execute. If no, change name near USE to your DB name
6. Then copy-paste-execute InsertScript (don't forget to change name, if needed)
7. Congrats, now you have database with some values.
8. In MS Visual Studio, file App.config change connection string to your MS SQL Server connection string
9. Run program (pss default user login\password user1\user1) You can change them in SQl Server in tblOperator
10. In order to create new RentOrder select Avalible tools and Show customers. Then select 1 ROW in each table and press Create order
11. Enter dates and confirm
12. To show all rent orders, choose tab orders and show all. Green ones are for tools "in rent", red - for outdated rent orders
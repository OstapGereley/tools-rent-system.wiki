S. I was studing on EPAM courses, learning .net and SQL
T. When suddenly we were told to create project in limited time using all our skills
A. So i was to gather all my knowledge and skills in order to finish project in time
R. Project was finished and it does what it was made for 


S. We were shown example project
T. Think of an idea to implemet
A. Analyzing example project and trying to find some simmilar themes 
R. It was decided to take Tools Rent System, because of its novelty and topicality


S. Customer wants to rent a tool, because he needs to fix his cuppboard
T. Create field, which will show tool availability
A. Using Sql Management Studio, created field Status. After testing found out that I need to fix dublicates. Fixed using ROW_NUMBER()
R. Now, using only 1 sql request, all avalible tools can be shown


S. Customer wants to rent a specific tool, but they are not avalible yet
T. Add field, showing end rent date for each tool
A. Using Sql Management Studio, fields with date of rent started and ended where added
R. Now it is easy to find out, when tool will be avaliable again

S. Opeartor wants to easily distinguish rent orders, which one is active or outdated
T. Do something, to make rows different
A. Using DataGridView properties and comparing values in cells, it is desided to highlight rows with colors
R. Now active rents are green and outdated rents are red


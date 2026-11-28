# python-password-manager-116
Team 16
Members: Isaac Swartzendruber, Luke Ault, Evan Austin.
As the world continues to develop technologically, the need for secure protection of passwords is needed. More platforms asks for username, password and security codes and it becomes overwhelming. That is why our proposal to fix this rising issue is to create a password manager that allows the user to access all of their passwords, store new passwords, and secures them from other users. This program will allow users to use a wide variety of passwords for different platforms without the fear of forgetting them.

Application Workflow: First the user must sign in and enter the correct password and username. Then once they have been authenticated they will have their passwords displayed and have 2 choices. They can search for the website or platform they want the password of and the program will display it conveniently. Or they can also choose to add a new password to their password manager and can enter the username, password, and even a security code. 


Core features: The program first must authenticate the user before allowing the user to continue. Then the program can display all of the passwords in the password manager. It can also get a username, password, and security code and store it in the password manager. Before storing the password it will check if it is a strong password, if not it will ask the user to make a stronger password. If the user creates a strong password, then it will make the user enter the password twice to make sure that there were no mistakes. 

Originality statement: While our program can be similar to a state machine, we will be using functions instead of massive if statements. This project is special because it takes all the code we have learned so far and utilize it all in one program. We cannot simply follow a previous lab or homework in order for the program to perform how we designed it to do. 

Course concept plan: This idea uses previously taught topics such as functions, dictionary, if statements, for loops for ASCII, while loops and much more. This project does not directly copy a workflow or core behavior because first the user must enter the correct information to first be able to continue in the project. 

Data and validation: Incorrect input could be handled differently based on where in the program it is inputted. For example, if the password to open the password manager is failed too many times then the program will close to protect from further guesses. Other invalid inputs will be more tolerant and will be programmed to avoid crashing the program. Most data will be passed and returned from functions, this allows the code to be easier for all members to understand what they are looking at. Also since we won't have global variables we don't run into the issue of using the same variable name in different places in the code. 

Team plan: 1 person does the authentication step where the user must sign in, if there are too many failed attempts the program will end.  The 2nd person must write the code to display all passwords in a neat and organized way that will be updated with each new password. Also the second person will write the code for the search option and the code to display the exact username and password. The 3rd person must write the code that allows the user to add new passwords and must check if it is a strong password and the user must enter it twice exactly to make sure there were no mistakes.

Initial testing plan: Dude idk

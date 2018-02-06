1. While in SOEN341_SA2/stack_overfull/frontend/

   `$ npm install` (install all the dependencies)

2. While in SOEN341_SA2/

   `$ pip install virtualenv`

   `$ virtualenv venv`

   Activate **venv**, look up online on how to do this it varies from os to os, 
   
   On Mac OS it's: `$ source venv/bin/activate`

   `$ pip install -r requirement.txt`

3. Get latest **settings.py** file and put it in the SOEN341_SA2/stack_overfull/stack_overfull directory

4. Create a file in SOEN341_SA2/stack_overfull/ called **stackoverfull.db**

5. While in SOEN341_SA2/stack_overfull/frontend/

   `$ npm install -g webpack` (if you don't have webpack)

   `$ webpack (generate a bundle)`

6. While in SOEN341_SA2/stack_overfull/ 

   `$ python manage.py migrate`

   `$ python manage.py runserver`

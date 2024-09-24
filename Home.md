Welcome to the django-danceschool-competitions wiki!
This project helps to simplify organisation of dance competitions. It takes care about following things:
1. Competition registration and checkin
2. Judging and calculating results
3. Info about current competition status (current stage,list of finalists, etc)

Currently it supports standard Mix&Match swing dance competition, but I'm going to add other formats like Strictly, Invitational, etc.

This wiki is an instruction for users, who want to try it. Working instance of this code is running here: https://scoring.pp.ua.

Information from this wiki is also available in video format here (in ukrainian language): https://drive.google.com/file/d/1_NpwcL4kNPOQTzSV6Bg4zF9uSS8OE460

Before we start, I assume, you are familiar with Mix&Match competition, so I will not describe these details here.

## Competition Roles
There are several user roles, who interact with application:
1. Hosts - most busy users, they organise competition and interact with admin panel of the application.
2. Judges - interact with forms for judging, based on judge roles set up by hosts.
3. Competitors - interact with competition registration and current information pages.

## Site authorisation and permissions for each of the roles
Hosts should be registered users with permissions to create competitions. 
Please register on mentioned above site and contact me after (taras.q3 __at__ gmail.com) to get such permission.
Registration is available on "Login" link at top of the site. I advise you to use Google authorisation to register, which will allow you not to create and remember compex password, but standard registration with manual "login/password" is also available.
If you already have it, you can add other users as well: please ask user to register on site too, and then open "Users" administration panel, select this user to edit, change "is staff" flag to true and add this user to "Competition Hosts" group.

Judges should also be registered users, as fr as they need to acess personalised forms on the site. But this category doesn't require to have admin permissions. 

Competitiors doesn't require to be registered on site at all, because they interact only with public accessible pages.

## Competition stages
There are 4 stages in supported Mix&match format. Future releases may support different number of the stages.
1. Registration

Hosts create competition, fill in obligatory fields, add judges, store it, and after that registration is available on main page of the site.
I advise to create qr-code for this link on main page, because it will be starting point for Judges and Competitors on all stages.
During this stage competitiors fill in their details in simple form, if registration is valid, they got competition number. 
Hosts check-in registered competitiors with their numbers at a venue of competition by setting 'Check In' flag in a list of available registrations.
Only checked-in competitors will be present in judging forms. 

2. Prelims

Hosts finish registration by changing the stage of competition to "Prelims" in admin page of cometition. 
Please make sure, you're saved competition after stage change, to apply it internally. 
During this stage competitiors are not available to register anymore. 
Judges got access to prelim judging forms based on roles set up by Hosts during competition creation.
Submitting results in this form makes judge decision final, and only Host will be able to change it from admin panel, if needed, so be carefull with this button. 
Judging form doesn't accept data if sanity requirements are not met (more or less Y/Mb, then requested). 
Comments fields are placed here only for judge usability and is not obligatory to fill in, but as you may know - it's helpful to have comments for each competitor.
Prelims stage is finished after last judge will submit their results. Application creates Y/Mb table with combined resutls and makes the list of the finalists according to prelims judging rules (will write these soon). Competitors have only the list of the finalists. Jusdges and Hosts have full Y/Mb table.

3. Draw

This stage is set up by application automatically after all judges submit their marks, and finalists are resolved.
Hosts create a pairs of finalists based on actual draw, and need to change state to Finals, when ready.

4. Finals

During this stage Judges have new judging forms for pairs defined by Hosts on Draw stage. Judging process is similar to Prelims in terms of submitting results and sanity checks. Winners list and skating table is created by application automatically after last Judge will submit their results.
Hosts may publish prelims/finals tables by setting "Publish results" flag in admin page of the competition. Usually it should be done after award ceremony to make judging process clear and open.










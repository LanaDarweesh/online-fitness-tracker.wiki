# Table of Content
1. [Introduction](#Introduction)

1. [System Architecture ](#System-Architecture )

1. [Design Patterns and Principles](#Design-patterns-and-Principles)

1. [Data Design](#Data-Design)

1. [User Interface Design](#User-Interface-Design)

1. [Dependencies](#Dependencies)

# Introduction 
## Purpose 
The purpose of designing a fitness tracker website is to provide users with a centralized platform to monitor, track, and optimize their fitness and wellness journey. By offering features such as activity tracking, goal setting, personalized recommendations, and social interaction, the website aims to empower users to achieve their fitness objectives more effectively. It serves as a valuable tool for tracking progress, gaining insights into health metrics, and staying motivated through gamification and community support. Additionally, the website facilitates data-driven decision-making by presenting users with actionable information and resources tailored to their individual needs and preferences. Ultimately, the purpose is to promote healthier lifestyles, encourage regular physical activity, and foster a sense of accountability and achievement among users.

## Scope
The scope for designing a fitness tracker website encompasses creating an intuitive user experience with seamless navigation and clear data presentation. Key features such as activity tracking, goal setting, and social interaction should be incorporated to engage users and enhance motivation. Data visualization tools enable users to easily track their progress, while personalization features offer tailored recommendations. Security measures are paramount to safeguard users' personal and fitness data, and optimization for performance and scalability ensures smooth operation as the user base grows. Accessibility considerations ensure inclusivity for all users, while a defined monetization strategy allows for sustainable revenue generation. Overall, the scope involves crafting a comprehensive platform that empowers users to achieve their fitness goals while providing a rewarding and enjoyable experience.

# System Architecture
## overview 
A fitness tracker is a website that monitors physical activity, health, and fitness. It tracks steps, calories, workouts, heart rate, and sleep patterns. Users can set and track goals, sync data with smartphones, and receive real-time feedback and insights to improve overall health and fitness.
The layered pattern is a design pattern used in software development to organize the codebase into distinct layers with specific responsibilities. Each layer in the pattern has a particular role and communicates only with the layers directly adjacent to it. This separation of concerns promotes modularity, making the system easier to understand, maintain, and scale.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/9a8d3400-cbbe-4d66-8b25-af9263da4bfc)


## Components
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/a23af26e-64b3-4756-929d-48aa82f07b28)


## Interactions
![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/3de316d3-7489-473f-b7f6-53467492ca82)

# Design Patterns and Principles 
## Design Patterns
1. Observer Pattern: The Observer pattern establishes a one-to-many dependency between objects, allowing multiple observers to be notified of changes in a subject (e.g., fitness data updates). This is useful for real-time updates and notifications to users.
1. Singleton Pattern: The Singleton pattern ensures that a class has only one instance and provides a global point of access to that instance. This can be useful for managing resources such as database connections or user sessions in a fitness tracker website.

## Principles
1. Single Responsibility Principle (SRP): Each class or module should have only one reason to change. For example, classes responsible for handling user authentication should not also be responsible for data persistence or fitness data analysis.
1. Interface Segregation Principle (ISP): Clients should not be forced to depend on interfaces they don't use. Interfaces should be specific to the needs of the client. For instance, different types of users (e.g., regular users, trainers) may require different interfaces or access levels in the system.
1. Dependency Inversion Principle (DIP): High-level modules should not depend on low-level modules. Both should depend on abstractions. This promotes decoupling and flexibility. For example, instead of directly instantiating a specific database class, the fitness tracker might depend on an abstract repository interface, allowing different database implementations to be used without changing the client code.

# Data Design
## Entity Relationship Diagram
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/8ac94d4a-3df0-476e-9178-f94bf037da88)

## Database schema
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/b0745b09-db2b-4d6c-bc24-98cbe5d1f9d8)

# User Interface Design
## Wireframes
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/4a720c51-906c-4ac5-ae3d-52a5e08918c9)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/1008ee32-603e-4e0a-a0de-c667ab2d829c)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/958dc590-0fcb-41e7-b90a-753bc8b2a81f)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/275daa76-c7ae-4ff5-98c5-8dff850312be)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/2ca3f74d-e6a3-4343-881d-2b7806a318da)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/4a51397a-4479-42ab-808c-0451cc3a6797)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/e0b98829-6cda-4941-a4a9-530f7e66320b)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/7ad6ef09-3b19-44d4-8b54-a30ce061bca7)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/41d90975-c2e8-41a0-b2b0-58cc237040ce)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/a33eace0-a169-4dd5-9a68-d3ce91da3a01)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/8eac304e-bf03-4e4c-bcd8-66c9c4359bae)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/c7060877-bc68-4c6e-a096-ccdcdc291532)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/97af413a-2882-45de-97e5-6fe329dfb6e0)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/d5bf4806-df08-41bb-9e7b-abaf03afff64)
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/e439f0f9-65b0-4bb8-9c1e-be2a1003eea8)

https://www.figma.com/file/BKvyWgSMY1FMiL64CCbxOJ/Untitled?type=design&node-id=0%3A1&mode=design&t=Siuam5CQhOtNXTB6-1

## User Guide
### Functional Documentation
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/5ff0705b-e85b-4a25-901d-210f8a9946b7)

This is the first page that will appear when the user open the website , there will be two options sign up or login.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/69844ac2-a534-4b5a-9d66-96389629aeaf)

This page will appear when the user click on login which means that the user has already an account so he will fill up his email and password, and there's a submit button.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/bf3c56bb-9dc7-4446-ab18-570eab32cf05)

This page will appear if the user press on forget password button, so he will update his password to a new one.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/91230d0b-3b83-46f6-9da3-cd4b6886610b)

This page will appear if the user click on sign up, the user must fill up his first name, last name, email and password.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/d4dc42b5-5bd3-40ba-87e5-0c76b7708039)

This page is the "get started" page to fill up the user information.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/788dc162-3729-4b97-a704-3969e4a934f1)

The user must fill up his height, weight, age, sex, if he has any special conditions and Goal.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/808e657d-944e-4244-b9f2-32d6b8b74be5)

The user should choose one of the plans that will appear.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/e16ad716-8d1c-4134-aa6b-d91b0acd44cd)

This page will include a summary of the plan that the user chose and the payment method.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/0e528f1a-4f60-44f3-a772-ff36f020982f)

This is the Home page that includes the progress towards goals, Upcoming Activities and Recent Achievements.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/37974629-6860-4a67-8957-4e89b0db4227)

This is the Account Page which includes the personal information of the user.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/aeb75fd5-0520-4468-beb6-084397a370dd)

This is the navigation menu which includes different sections in website such as Dashboard, Activity Tracker, Nutrition Tracker, Calendar and Profile and Settings.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/0ce0facc-123b-4cc8-a6c1-337dec0f83c1)

This is the Activity Tracker page which includes details such as exercise type, duration, intensity, distance, and calories burned, Users may also have the option to add notes.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/4f38cd4c-b374-49ff-b8c8-d9f4c777756d)

This is the Nutrition Tracker page which includes details such as exercise type, duration, intensity, distance, and calories burned, Users may also have the option to add notes.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/e77f949b-31e6-47c2-8429-ebaed216d659)

This is the Calendar page which the user can view color-coded events for different types of activities and navigate between dates to see past and future entries.

![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/8a8ae758-59bf-4a66-9284-fa76fea67727)

This is the Profile and Settings page where user can manage their account information, and this page includes Update Personal Updates, Change Password, Change Info and Change Plan.

### Task-Oriented Documentation
#### How to login?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/3a9a9e94-4f01-4bb4-b819-4cbd0f9acf6e)

1. Click on login button.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/bf6b5055-f860-47b2-8794-69a0ed42eb89)

2. Put your username and password then submit ,if you forgot your password you can click on forget password to create new password. 

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/5a43aa10-6a31-42dc-bc05-fc773d06266f)

3. When you click on forget password this page will appear , you should put your email or phone number and you will receive an email or message to change it.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/6f913578-4937-4bc2-82fe-eace911f8b88)

4. When you press submit it will take you to start page.

#### How to sign up?   
 
![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/7dd0341a-c252-43c6-83fe-2c7a4c423e1a)

1. First you should click on sign up.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/344aa8b2-a0f6-440f-9101-37166baa4a56)

2. The user should enter his email, password, phone, first name and last name, if you forget your password you should click on forget password

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/4fd41d00-7385-48bf-a586-4bdc97b236ea)

3. When you click on forget password this page will appear, you should put your email or phone number and you will receive an email or message to change it.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/6f913578-4937-4bc2-82fe-eace911f8b88)

4. When you press submit it will take you to start page.

#### How to add your information?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/6f913578-4937-4bc2-82fe-eace911f8b88)

1. Click on info.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/aabc114a-484f-427f-ba81-95ba3e1aa223)

2. Add your hight ,wight, age, sex, any information if you have any disease or special condition and set your goal, then click submit.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/28c32a13-8a68-44ef-b86e-52253ed26a93)

3. When you click submit this page will appear it have many plans based on information you entered you can click on select to choose the plan.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/ea8eb454-ab53-4409-830f-8ccdef5c2367)

4. When you enter select more details about the plan will appear, if you like the plan add a payment method then press confirm.
 
#### How to view the account page?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/32e48add-3af7-4d99-ba2f-1ed76141f29a)

1. Click on the dark circle on the top.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/b12ede7f-e7ff-4e94-9ea8-1e5558815fa7)

2. Then the account page will appear.

#### How to view the menu?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/32e48add-3af7-4d99-ba2f-1ed76141f29a)

1. Click on three dashes on the top.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/44b8cb64-cf66-4277-86e9-bea0e840d80a)

2. Then the menu will appear, you can view the dashboard ,activity tracker ,nutrition tracker ,calendar and profile and sittings.

#### How to update personal details?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/44b8cb64-cf66-4277-86e9-bea0e840d80a)

3. Click on profile and sittings from menu.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/f4b2f5da-501e-4054-b6c1-b5757154ac87)

4. Then click on update personal info. 

#### How to change password?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/44b8cb64-cf66-4277-86e9-bea0e840d80a)

1. Click on profile and sittings from menu.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/f4b2f5da-501e-4054-b6c1-b5757154ac87)

2. Then click on change password.

#### How to change info?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/44b8cb64-cf66-4277-86e9-bea0e840d80a)

1. Click on profile and sittings from menu.

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/f4b2f5da-501e-4054-b6c1-b5757154ac87)

2. Then click on change info.

#### How to change plan?

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/44b8cb64-cf66-4277-86e9-bea0e840d80a)

1. Click on profile and sittings from menu. 

![image](https://github.com/LanaDarweesh/online-fitness-tracker/assets/163130725/f4b2f5da-501e-4054-b6c1-b5757154ac87)

2. Then click on change plan.

## Navigations 
1. Homepage/Dashboard:
Upon logging in, users are directed to the homepage or dashboard, which serves as the central hub for accessing key features and information.
The dashboard provides an overview of users' fitness data, including summary statistics, upcoming activities, recent achievements, and progress towards goals.
1. Navigation Menu:
A prominent navigation menu or toolbar is usually located at the top or side of the screen, providing easy access to different sections and features of the website.
Common menu items may include "Dashboard," "Activity Tracker," "Nutrition Tracker," "Goals," "Calendar," "Profile," and "Settings."
1. Activity Tracking:
Users can log their workouts and physical activities using the activity tracking feature.
They navigate to the activity tracker section, where they can input details such as exercise type, duration, intensity, distance, and calories burned.
Users may also have the option to add notes, tags, or categorize activities for better organization.
1. Nutrition Tracking:
Similarly, users can track their dietary intake and nutritional habits using the nutrition tracker feature.
They access the nutrition tracker section, where they can log meals, snacks, and beverages consumed throughout the day, along with nutritional information such as calories, macronutrients, and micronutrients.
1. Goal Setting:
Users set specific fitness goals and track their progress towards achieving them.
They navigate to the goals section, where they can define goals related to weight loss, muscle gain, endurance improvement, or other fitness targets.
The website provides feedback and motivation to help users stay on track and reach their goals.
1. Calendar:
Users can plan and schedule their workouts, set reminders, and visualize their activity history using the calendar feature.
They navigate to the calendar section, where they can view color-coded events for different types of activities and navigate between dates to see past and future entries.
1. Profile and Settings:
Users manage their account information, customize preferences, and adjust privacy settings in the profile and settings section.
They can update personal details, set preferences for notifications and reminders, and configure privacy settings for sharing data with others.

## UI Components
1. Dashboard: The dashboard serves as the homepage of the fitness tracker website, providing users with an overview of their fitness-related data. It typically includes widgets or cards displaying summary information such as daily activity stats, upcoming workouts, recent achievements, and progress towards goals.
1. Activity Tracking: This component allows users to track their workouts and physical activities. It may include forms or input fields for recording details such as exercise type, duration, intensity, distance, and calories burned. Users may also be able to add notes, tags, or categorize activities for better organization.
1. Calendar: A calendar view enables users to plan and schedule their workouts, set reminders, and visualize their activity history over time. It may display color-coded events for different types of activities and allow users to navigate between dates to view past and future entries.
1. Nutrition Tracker: This component helps users monitor their dietary intake and nutritional habits. It may feature a food diary where users can log meals, snacks, and beverages consumed throughout the day, along with nutritional information such as calories, macronutrients, and micronutrients.
1. Goal Setting: Goal setting allows users to define specific fitness objectives and track their progress towards achieving them. Users can set goals related to weight loss, muscle gain, endurance improvement, or other fitness targets, and the website provides feedback and motivation to help them stay on track.
1. Profile and Settings: The profile and settings section allows users to manage their account information, customize preferences, and adjust privacy settings. Users can update their personal details, set preferences for notifications and reminders, and configure privacy settings for sharing data with other users or social networks.
1. Social Features: Social features encourage community engagement and interaction among users of the fitness tracker website. This may include activity feeds, leaderboards, challenges, and sharing options that enable users to connect with friends, join groups, and celebrate achievements together.

# Dependencies
## External Libraries
1. Spring Framework: One of the most popular Java frameworks for building web applications. It provides comprehensive infrastructure support for developing Java applications.
1. Spring Boot: A part of the Spring Framework, Spring Boot is an opinionated framework that simplifies the setup and development of Spring-based applications. It's commonly used for creating RESTful APIs and backend services.
1. Hibernate: An object-relational mapping (ORM) framework for Java. Hibernate simplifies database programming in Java applications by handling the mapping between Java objects and database tables.
1. Apache Tomcat: A web server and servlet container that is often used to deploy Java web applications. It provides a runtime environment for Java Servlets and JavaServer Pages (JSP).

## Services
1. Nutrition APIs: APIs such as the USDA FoodData Central API or nutritionix API provide access to extensive databases of nutritional information for various foods and ingredients. Integrating such APIs enables users to track their calorie intake, macronutrient consumption, and overall nutrition within the fitness tracker website.
1. Location and Mapping APIs: Services like Google Maps API or Mapbox API can be integrated to provide features like tracking outdoor activities such as running or cycling routes, displaying maps of workout locations, and calculating distances traveled.
1. Weather APIs: Integrating weather APIs such as OpenWeatherMap API or the Weatherstack API allows the fitness tracker website to provide users with weather forecasts and conditions relevant to their outdoor workouts or activities.
1. Payment Gateways: If the fitness tracker website offers premium features or subscription-based services, integration with payment gateways like Stripe, PayPal, or Braintree allows users to securely make payments and manage their subscriptions.
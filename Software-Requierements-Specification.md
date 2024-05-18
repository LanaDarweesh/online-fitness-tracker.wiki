Table of Content
1. [Introduction](#Introduction)

1. [Actors/Roles](#Actors )

1. [Context](#Context)

1. [Use case](#Use-case)

1. [Functional Requirements](#Functional-Requirements)

1. [Quality Attributes](#Quality-Attributes)

1. [Constraints](#Constraints)

1. [Assumptions](#Assumptions)

# Introduction
Welcome to our fitness tracker website, where your journey to a healthier, more active lifestyle begins. Our platform offers a comprehensive suite of tools designed to help you track and optimize your fitness journey with ease and precision. Whether you're a seasoned athlete or just starting out on your fitness journey, our user-friendly interface and advanced tracking capabilities cater to all levels of experience and fitness goals. From monitoring your daily steps and calories burned to analyse your workouts and sleep patterns, our website provides valuable insights to empower you in achieving your fitness objectives and offer dietary advice. Join our community today and take the first step towards a fitter, healthier you!

# Actors/Roles
1. User: Individuals who register on the platform to track activities, set goals, and access resources for their fitness journey.
2. Nutritionists: Professionals providing nutritional guidance through articles, meal plans, and personalized consultations to support users' fitness goals.
3. Fitness Experts: Experts in exercise science and training, offering tailored workout plans, tips, and motivational content to help users achieve their fitness objectives effectively and safely. 

# Context
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/f971ecf8-bc57-42ef-9b0d-d4acee9e7cb5)

# Use Case
![image](https://github.com/HalaSadooq22/Fitness-Tracker/assets/163131202/914ff4b6-a6bf-4abf-a3f1-56c858461cb7)

| Use case name | Manage their profile |
---|---
|Primary Actors| User |
|Secondary Actors|  None |
|Precondition| Before accessing any personalized features or tracking capabilities, users may need to create an account and log in |
|Postcondition| After editing personal information such as name, email address, or profile picture, the postcondition would be that the changes are successfully saved and reflected in the user's profile |
|Description | Managing an account on a fitness tracker website involves accessing account settings, potentially logging in, viewing and editing personal information, adjusting privacy settings, managing connected apps and devices, updating notification preferences, handling subscriptions (if applicable), saving changes, and optionally logging out for security. This process empowers users to customize their experience and ensure their profile information and preferences are accurate and tailored to their needs |

| Use case name | Track Activity |
---|---
|Primary Actors| User |
|Secondary Actors|  None |
|Precondition|  Users may need to create an account on the fitness tracker website and log in to access activity tracking features. This ensures that their activity data is stored and accessible across devices |
|Postcondition| After users track their physical activities, such as steps taken, distance traveled, or calories burned, the postcondition is that the activity data is accurately recorded and saved in their profile |
|Description | Tracking activity on a fitness tracker website involves users selecting, starting, and monitoring various physical exercises. They record metrics like steps, distance, duration, and calories burned. Optional features include real-time feedback, pausing/stopping, and syncing data with wearable devices. Users review summaries, save data, analyze progress, set goals, and receive insights. This process supports users in monitoring their fitness, understanding their progress, and achieving their health goals effectively |

| Use case name | Set Fitness Goal |
---|---
|Primary Actors| User |
|Secondary Actors|  None |
|Precondition| Users may need to complete their health profile by providing relevant information such as age, weight, height, gender, fitness level, and any existing medical conditions. This data helps personalize goal recommendations and tracking  |
|Postcondition| After users have selected their desired fitness goals, the postcondition is that the goals are successfully saved and registered within their account on the fitness tracker website |
|Description | Setting fitness goals on a fitness tracker website involves users accessing the goal-setting feature, selecting specific health objectives, defining parameters, committing to achievement, tracking progress, receiving feedback, celebrating achievements, and adapting goals as needed. This process empowers users to take control of their health, stay motivated, and work towards improving their fitness levels effectively |

| Use case name | Access Resources |
---|---
|Primary Actors| User |
|Secondary Actors|  None |
|Precondition|  Users need to have an account on the fitness tracker website and be logged in to access the available resources. This ensures that the website can personalize the resources and track users' interactions with them |
|Postcondition| After accessing the resources, users have successfully utilized the content or features provided by the fitness tracker website. This may include viewing workout plans, participating in challenges, accessing educational articles, or watching guided exercise videos |
|Description | Accessing resources on a fitness tracker website involves users exploring, selecting, and utilizing various tools, content, and features to support their health and fitness goals. Users navigate to the resources section, explore available content, select relevant resources, access content and features, utilize tools, learn and develop skills, integrate tracking data (if applicable), and engage with the community for motivation and support. This process empowers users to make informed decisions, stay motivated, and achieve their health and fitness objectives effectively |

| Use case name | Providing Nutritional Guidance |
---|---
|Primary Actors| Nutritionists |
|Secondary Actors|  None |
|Precondition|  The fitness tracker website must have qualified nutritionists, dietitians, or health professionals available to provide accurate and reliable nutritional guidance |
|Postcondition|  Users receive personalized nutritional recommendations based on their health profile, goals, dietary preferences, and any relevant medical conditions |
|Description | Providing nutritional guidance on a fitness tracker website involves offering personalized advice, educational content, meal plans, and support to help users make informed decisions about their diet and achieve their health goals. Users access guidance through their profile setup, receiving tailored recommendations, educational resources, meal plans, and integration with nutrient tracking. They receive feedback and support from nutrition professionals, track their progress, and engage in continued learning and behavior change. Overall, the goal is to empower users with the knowledge and tools needed to make sustainable dietary choices for improved health and well-being |

| Use case name | Personalized Consultations |
---|---
|Primary Actors| Nutritionists |
|Secondary Actors|  None |
|Precondition| The fitness tracker website must offer personalized consultation services provided by qualified professionals, such as nutritionists, personal trainers, or health coaches |
|Postcondition| Users receive personalized recommendations and advice from the consultation session based on their health profile, goals, and concerns. This could include nutrition guidance, workout plans, lifestyle changes, or strategies for improving overall well-being |
|Description | Personalized consultations on a fitness tracker website involve users scheduling appointments, setting up their health profiles, and engaging in one-on-one discussions with qualified professionals such as nutritionists or personal trainers. During the session, users receive tailored recommendations and develop action plans to achieve their health goals. Follow-up options are available for monitoring progress, and users are empowered with knowledge and resources to make informed decisions about their lifestyle. Implementing the recommendations leads to improved health outcomes, supported by ongoing guidance and support from the professional |

| Use case name | Offering Tailored Workout Plans |
---|---
|Primary Actors| Fitness Expert |
|Secondary Actors|  None |
|Precondition| The fitness tracker website must have qualified fitness professionals, such as personal trainers or exercise physiologists, available to create tailored workout plans |
|Postcondition|  Users receive personalized workout plans tailored to their goals, fitness level, preferences, and any relevant medical considerations. These plans may include details such as exercise selection, sets, reps, intensity, duration, and frequency |
|Description | Offering tailored workout plans on a fitness tracker website involves personalized programs designed by fitness professionals to help users achieve their fitness goals safely and effectively. Users set up profiles, discuss needs, and receive customized plans with varied exercises and progression. Safety and effectiveness are prioritized, with access to instructional content and integration with tracking features. Feedback and adjustments ensure continued progress, fostering engagement and support for users throughout their fitness journey |

# Functional Requirements
1. The user shall create account.
1. The user shall manage the profile.
1. The website records steps, distance, calories burned and other fitness metrics.
1. The user shall set fitness goals.
1. The website shall display summaries of user's fitness progress.
1. The website shall send reminders, achievement notifications and goal updates.

# Quality Attributes
1. The website shall load quickly.
1. The website shall secure user login and access control to prevent unauthorized access.
1. The website shall be accessible 24/7.
1. The website shall regularly back up user data and have recovery mechanisms.
1. The website shall provide a pleasant and efficient interaction for users.

# Constraints
1. Complying with health and data protection regulations, especially regarding personal health information.
1. Optimizing loading and response times, ensuring reliability, and minimizing downtime.
1. Prioritizing user-friendly interfaces, responsiveness, and accessibility.
1. Safeguarding user data privacy, implementing secure authentication, and protecting transactions.

# Assumptions
1. Expecting users to actively engage with tracking features and social aspects.
1. Believing users have clear fitness goals and are motivated to achieve them.
1. Expecting users to be comfortable with technology and have access to compatible devices.
1. Assuming users will adhere to guidelines for exercise and dietary practices.
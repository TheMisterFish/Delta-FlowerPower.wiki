# Flower Power

Welcome to the Git wiki from the Flower Power project. In this git repository is the source code from the project. There are also references to research documents which are on Google Drive. You can read those documents with the provided link. Using the table of contents below you can navigate to the different sections of the wiki.

[[_TOC_]]

## Project description
For the Flower Power project there has to be a system which can detect and recognize wild flowers. With this system it will be possible to monitor the growth of wild flowers in the Netherlands. It will give insight in when a specific flower species is becoming extinct.

## Context
The context of the project is in the agriculture and big data section. The past 50 years more and more pesticides, herbicides and fertilizers have been used. This causes serious damage to the earth. This also has a big effect on the biodiversity. One of the consequences is the reduction in the amount of wild flowers. This then has an impact on the insects and the animals. For this reason it is very important to keep track of which flower species are still present. To dot this there is going to be an AI-model which can tell the flower density per species in an area. This will be done with photos of the area which are made with a drone or a smartphone. Those photos will get recognized by the AI and the AI can tell how many flowers and which kind of flowers are present on the photo.

## Research document
For the project the following main question has been formulated:

*How can the amount of wild flowers per species in an area be counted with the help of drones and AI?*

To answer the main question the following subquestions have been formulated:
- What already exists?
- What is the best way to make something which can detect flowers?
- How can we use AI to detect flowers?
- What is the best way to save data?
- How do we train an AI?

The whole document with the findings can be found on the Google Drive:\
https://docs.google.com/document/d/19REpsjzi0MuGjGYZqE1obHbBgceUDmatX4TWKRYIMp4

## AI detection comparison
Based on the research document two AI object detection models have been tested. These two models are the Yolo-V5 model and the Faster R-CNN model. Below are two image which have been detected with the help of AI object detection models. Left is Faster R-CNN and right is Yolo-V5.\
![bloemen_detectie_fasterrcnn](uploads/4006e693647a3bf7feb29ac8796f4fcb/bloemen_detectie_fasterrcnn.png)
![bloemen_detectie_yolov5](uploads/34288a10f19e85fece5cdf918a5fb0cd/bloemen_detectie_yolov5.png)\
In the image there are a couple of numbers. There numbers indicate the *confidence score* of the AI object detection model. With Faster-RCNN the confidence score is between 0 and 100. With Yolo-V5 this is between 0 and 1. The higher the number the more confident the AI object detection model is.\
More results can be found in the document on Google Drive:\
https://docs.google.com/document/d/1YVkmEUrh8t8Lt8iw2zA4nqpMiIbE_Pdl_nhj9UJ_0wo

## C4 model and ERD
To get a global picture of the system the C1 and C2 models have been made. To get insight in the data of the system an ERD has been made. Below are the C1 and C2 models:\
![c1model](uploads/e1e4e1b4cf889379ddd5b855d25e2284/c1model.png)\
![c2model](uploads/76fa75fa80b62e3800f3f00808ec0f0b/c2model.png)\
The description of the C1 and C2 models and the ERD can be found on the Google Drive:\
https://docs.google.com/document/d/1eSJwW6OLRmrHpKdurMdM97w30baIAsbezhOkjO6uwsE

## Analysis document
After making the C4 models and the ERD the analysis document was created. With the help of thi analysis there was more insight in the project. In this document the following components have been analysed:

- Research platform
- Field application
- The drone

The analysis can be found in the document on Google Drive:\
https://docs.google.com/document/d/1RHH_plojHvl3ATZJsB8HeHkqnroTYfKgVUQsQhQPsUw

## Drone research
After the analysis document the drone has been researched. In this document the following main question has been answered:

*How can we best use the drone for the Flower Power project?*

These are the following subquestions:
- How can the drone be programmed?
- How can we deal with the video feed or pictures made by the drone?
- How can we measure distance in an image?
- How can new GPS coordinates be calculated in an image?
- How can the drone system be tested?

The drone research document can be found on Google Drive:\
https://docs.google.com/document/d/1pBu-ZVqjOnzFFJHbiUs8gsVU5jCz92nighDKfFkmK-k

## Frontend document
Once the structure of the project was finished the frontend was going to be analysed. This was done with the help of the frontend document. In this document a style guide was created. Along with wireframes and prototypes to better visualize the final product. In this document there is also a short research on the framework for the research platform. 

The frontend document can be found on Google Drive:\
https://docs.google.com/document/d/1qn7TAXGnAOwF8CPEYEIXs8IVy8lvws6R4g8G1nl1aWU

## Field application document
After the frontend document was created and the research platform was researched the field application was next. In this document there is a thorough research of the best way to create the field application. These two main points have been looked at:
- Native or hybrid desktop application
- How to integrate it with our project

The field application document can be found on Google Drive:\
https://docs.google.com/document/d/1aMEYpZ7nrpge8rgR7V3Ip8YDP24id1scQ9oli90lwuY

## Docker & CI/CD
The Flower Power project is using Docker and CI/CD to create a steady workflow. With the help of docker everything can be deployed instantly and on any system. Thanks to CI/CD the changes to GitLab get tested and deployed automatically.\
The setup of this can be found on Google Drive:\
https://docs.google.com/document/d/1xQOoRWDBGy3X6q4E4_7fjLrQmLUYu1GwI6I_9BplWsw

## Project management
Finally to manage the project there is the Project management document. In this document the use of Git and Drive are explained.\
The project management document can be found on Google Drive:\
https://docs.google.com/document/d/1JkAtTbPRqSjWy9C8OKu_sgTefqc7mUfuSZlQjQOFBx8
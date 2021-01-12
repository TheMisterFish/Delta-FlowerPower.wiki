On this wiki page you can read what the research platform is and how it fits into the Flower Power project.

[[_TOC_]]

## Requirements
 - Npm 6.13.4 (or higher)

## Getting started
### Development
The python server is part of the field application! To start it you follow these steps:
1. Clone or download the repository.
2. Open the command line in `nginx/research_platform`.
3. Run `npm i`
4. Run `npm run serve`.

### Production
To build it you change step 4 with this command: `npm run build`

## Landing
On opening the research platform you will see the landing screen. This is the login screen.

![flowerpower_login](uploads/5f07306a048fe15f4fa5abb567e78c73/flowerpower_login.png)

You can login with one of the two initial accounts. These accounts can be found at the MongoDB page.

## Navigation menu
The following items can be found in the navigation menu:

![sidebar](uploads/3c7f3db4a22e0722911f0051d783a084/sidebar.png)

 - The dashboard is the main page
 - The research section is where researches can be created, edited or viewed
 - The areas section is where areas can be created edited viewed or deleted
 - The models section, here are all the available models and the possibility to upload weights
 - The users section, here you can add and view users

## Research page
On this page new researches can be added. To add a research the following fields need to be filled in:

- Name
- Description
- Area

Once the research is created it can be used in the field application.

## Area page
The UI for creating an area looks like this:

![create_area](uploads/8aaa8f6881af0156fff9e9a546abe9d1/create_area.png)

As you can see to create an area a google maps map is used to define the area boundaries. The slider under the map determines the rotation of the selected area. Just like a research an area also needs a name and a description.

## Model page
On the model page the available ai models are listed. Once you click on an ai model you get the possibility to upload weights for the model. It is also possible to remove the weights.
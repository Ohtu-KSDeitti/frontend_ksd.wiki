## Front end

The front end of the app is written in JavaScript and React and styled with bootstrap components and css features.

The main React component is in App.js that refers to other components of the app. Components can be found in the 
src -> components -> templates -> eg. MainPage.js.

All the designed pictures can be found in src -> logos-folder. The canva designs use 
[free media lisence](https://www.canva.com/policies/free-media/).  

The front end will not work without correct env variables. You can get the variables from the product owner. Then you can create .env file in the front end folder and add REACT_APP_PORT, REACT_APP_GATEWAY_URI, REACT_APP_SERVICE_ID, REACT_APP_REGISTRATION_TEMPLATE and REACT_APP_USER_KEY variables. 

[Front end repository](https://github.com/Ohtu-KSDeitti/frontend_ksd)

### Front end style

Front end is done using React-Bootstrap framework with some css customization.

The front end was designed with canva.com. 

The main background: ![Main background](https://github.com/Ohtu-KSDeitti/frontend_ksd/blob/main/src/logos/Uusin.png)

The logo was designed by the team 6/21. ![Logo](https://github.com/Ohtu-KSDeitti/frontend_ksd/blob/main/src/logos/KDLOGO.png)

The app uses googles font Dancing Script as a font for the headers (https://fonts.googleapis.com/css2?family=Dancing+Script&display=swap).
As for the text the app uses font Cantarell and font-size is 20px and the color is rgb(61, 57, 57).

Navbar custom uses background color lightgreen.

The full index.css can be found in [index.css](https://github.com/Ohtu-KSDeitti/frontend_ksd/blob/main/src/index.css).
# Ex.05 Complex Problem: Restaurant Website
## Date:20-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
<html>
    <head>
        <title>DEERAN AND CO</title>
        <link rel="stylesheet" href="HOME.CSS">
    </head>

    <body >
      <div class="container">
        <!-- Navigation Bar -->
        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <div class="heading">
            <h1 >DEERAN AND CO</h1>
            <h2>The Royal Taste, we believe great food brings people together</h2>
        </div>
        
        <p class="quot">"Welcome to Foodie's Paradise – Experience the Taste of Happiness!"

        </p>

        <p class="d">
           "Amazing food, wonderful atmosphere, and excellent service. Definitely a place worth visiting!"
        </p>

        <div class="gallery">
            <div class="interior">
                <img src="INDOOR - Copy.webp">
            </div>

            <div class="interiror">
                <img src="ou.webp">
            </div>
        </div>
        <div class="footer">
            &copy; HEMAVARSHA  -26005666
        </div>


    </body>
    
 
</html>


     body {
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: lightpink;
        
        }
        
          

        h1 {
          font-size: 100px;
          color: #E75480;
          text-align: center;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-size: 42px;
            text-align: center;
            color: rgb(255, 0, 102);
            font-style: italic;
        }

        .quot {
             font-size: 23px;
             font-style: italic;
             margin-top: 22px;
             text-align: center;
             color:rgb(255, 0, 102);
        }
        .d{
            font-size: 22px;
            font-style: italic;
            margin-top: 22px;
            text-align: center;
            color: rgb(255, 0, 102);
        }
         .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
           
         
        }

        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
        }

       
        .gallery {
            display: flex;
            justify-content: space-around;
            gap: 40px;
            margin: 30px auto;
            width: 90%;
        }

        .interior img, .interiror img {
             width: 100%;
             height: 350px;
            object-fit: cover;
        }


        .footer
        {
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: none;
            bottom: 0;
            width: 100%;
        }

        <!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Admin</title>
    <link rel="stylesheet" href="MENU.CSS">
</head>
<body>

   <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
    </div>


    <div class="heading">
            <h1 >MENU</h1>
          
    </div>
    

    <div class="cards">

        <div class="card">
            <img src="creamycheddarchicken.jpg">
            <h2>CRISPY SALMON</h2>
            <p>$899</p>
        </div>

        <div class="card">
            <img src="GREEK MEATBALLS.jpg">
            <h2>CREAMY  CHICKEN</h2>
            <p>$1299</p>
        </div>

        <div class="card">
            <img src="vegan.webp" >
            <h2>VEGAN DELIGHT</h2>
            <p>$999</p>
        </div>

        <div class="card">
            <img src="BUTTERY MUSHROOMS.jpeg" >
            <h2>GREEK MEATBALLS</h2>
            <p>$1499</p>
        </div>

        <div class="card">
            <img src="creamycheddarchicken.jpg">
            <h2>BUTTERY MUSHROOM</h2>
            <p>$1199</p>
        </div>
       

        <div class="card">
            <img src="creamy-dessert-.avif" >
            <h2>CREAMY DESSERT</h2>
            <p>$599</p>
        </div>

         <div class="card">
            <img src="formerly freepik.avif" >
            <h2>FORMERLY FUTURE</h2>
            <p>$599</p>
        </div>

         <div class="card">
            <img src="CHOCOLATE.jpg" >
            <h2>CHOCOLATE CAKE</h2>
            <p>$599</p>
        </div>


       

    </div>

    <div class="footer">
            &copy; HEMAVARSHA  -26005666
    </div>

  
</body>
</html>


         body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
         }


        body {
            background-color: lightpink;
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
        }
          



        .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
         
        }

       
        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
        }

        h1 {
          font-size: 100px;
          color: #E75480;
          text-align: center;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-style: italic;
        }

        .cards {
           display: grid;
           grid-template-columns: repeat(8, 1fr);
           gap: 12px;
           padding: 0 20px;
        }

        .card {
            background-color: rgb(220, 245, 234);
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            min-width: 0;
        }

        .card img {
              width: 100%;
              height: 190px;
              object-fit: cover;
              border-radius: 10px;
        }

        .card h2 {
            font-size: 24px;
            margin-top: 12px;
            margin-bottom: 15px;
        }

        .card p {
            font-size: 16px;
            margin-bottom: 2px;
        }



        .footer{
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: Fixed;
            bottom: 0;
            width: 100%;
        }



        <html>
<head>
    <meta charset="UTF-8">
    <title>Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

   <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
    </div>


    
    <h1 >ADMIN</h1>
          
    
  <CENTER>  

    <div class="cards" >

        <div class="card">
            <img src="h.jpeg">
            <h2>OWNER</h2>
          
        </div>

        <div class="card">
            <img src="dhoni.jpg">
            <h2>FOUNDER</h2>
         
        </div>

        <div class="card">
            <img src="ronaldo.jpg" >
            <h2>CO-FOUNDER</h2>
            
        </div>

        <div class="card">
            <img src="ajith.jpg" >
            <h2>MANAGER</h2>
          
        </div>

        <div class="card">
            <img src="Professor.jpg">
            <h2>CASHIER</h2>
         
        </div>
       

    </div>
  </CENTER>

    <div class="footer">
            &copy; HEMAVARSHA  -26005666
    </div>


</body>
</html>   

       body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }

        
        body {
            background-color: lightpink;
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
        }
          

        h1{
          font-size: 100px;
          color: #E75480;
          text-align: center;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-style: italic;
        }


       .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
         
        }

       
        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
            
        }

        .cards {
           display: grid;
           
           gap: 12px;
           padding: 0 20px;
           align-items: center;
           justify-content: center;
           display: inline-block;
           
        }

        .card {
            background-color: beige;
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            min-width: 0;
            display: inline-block;
            margin: 20px;

        }

        .card img {
              width: 100%;
              height: 190px;
              object-fit: cover;
              border-radius: 10px;
        }

        .card h2 {
            font-size: 24px;
            margin-top: 12px;
            margin-bottom: 15px;
        }

        .card p {
            font-size: 16px;
            margin-bottom: 2px;
        }


        .footer{
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: Fixed;
            bottom: 0;
            width: 100%;
        }



<html>
    <head>
        <title>CONTACT</title>
        <link rel="stylesheet" href="CONTACT.CSS">

    </head>
   
    <body>
         
        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1 class="h1">CONTACT </h1>


        <div class="details">
            <h2>Visit us at:</h2>
            <p>
                Saveetha Engineering College (Autonomous)<br>
                Saveetha Nagar, Thandalam, Sriperumbudur Taluk<br>
                , Kancheepuram District (near Chennai), Tamil Nadu –<br>
                602105, India
            </p>

            <h2>Phone:</h2>
            <p>+91 9585170330</p>

            <h2>Email ID:</h2>
            <p>hemavarsha134@gmail.com</p>
        </div>

        <div class="footer">
            &copy; HEMAVARSHA  -26005666
        </div>

    </body>
</html>



        body {
            background-color: lightpink;
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: lightpink;
        }
          
        
        .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
         
        }

        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
        }

        
            

        .h1{
            font-size: 100px;
          color: #E75480;
          text-align: center;
          margin-top: 15px;
          letter-spacing: 4px;
        }
        h2{
            color: gainsboro;
        }

        p{
            font-size: 20px;
            color: antiquewhite;
            font-style: italic;
        }

        .footer
        {
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: fixed;
            bottom: 0;
            width: 100%;
        }

        .details {
          margin-left: 50px;
        }


```


## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.

#       VACCINE TRENDS

                                         
In this project we have created a website that would help users know about the vaccination trends of all  the states of the USA. We have forecasted the vaccination trends using the machine learning modelling and this website also contains interactive data visualizations that would give more information on the  vaccines and it provides the information about the distribution, utilizations of the distributed vaccines in United States.

video link: https://youtu.be/Ivnu2FWVckk

THE STORY

 
• Edward is a 23-year-old college student. He likes to travel all over the 
USA but due to the pandemic he has stopped travelling and he wanted to 
start travelling once again but he wanted to be travel to the states which 
have high vaccination rates in an order to be safe as the virus is still there 
and mutating and he wanted to see in his intended date to travel what 
would be the vaccination rate of that particular state.



WEBSITE FEATURES

The website contains 3 pages. 
the first page is the home page and next page is the forecasting page and the next one is the visualization page.

This is the website home page 

# home page image 

Here you can see the navigation bar which would help you direct to the various sections of the website.

when you press on the locator's section of the navigation bar 

* The website has provided the information on the nearest vaccination Center and information to check whether the person can be a vaccinator.

# Locators image

When you press the information on the navigation bar. you are directed to the information section where you can shown some trustworthy websites on would provide actual information on the covid-19 situation whether it would be vaccines or the death rate or the infections.

# information tab

when you press on the contact on the navigation bar you would direct to the navigation section where you can write your query or any information you wanted to know. if have also included contact information like phone number and the email id you can reach us there.

# Contact tab

 All of these user queries gets stored in our firebase database.

#firebase database image

Forecasting page:
you are redirecting to the forecasting page when you go to more and then press the forecasting.

* Website provides the forecast of people fully
vaccinated per hundred for all the states of
the United States.
* Here the user can select the state of his
choice from the dropdown menu and can view
the forecasting.

# Forecasting image


These data visualizations are created by using Tableau. The Forecasting data generated from the Machine Learning Model is
Loaded and plotted using Line plot.

* We have used the data from the Kaggle data source.
https://www.kaggle.com/paultimothymooney/usa-covid19-vaccinations


* We have used ARIMA( AutoRegressive Integrated Moving Average)  model to generate the forecasting of Fully vaccinated per hundred for the next 90 days for all the states of the United States.

# ml first image

* We are saving the generated forecasted data into a CSV file which is then-Fed to Tableau to generate the visualization.

#ml second image

On this page, the user can select the state of his choice from the dropdown menu and can view the forecasting.

# forcasteing page image.

#  states images.

# Visualization Page:

* The user will be provided with various visualizations of the vaccination trends.

* We can get the info of vaccine utilization,  vaccines per hundred, a highest vaccinated state in a visual form.
The user can hover on these visualizations for  the detailed information

Visualizations:









#       VACCINE TRENDS

                                         
In this project, we have created a website that would help users know about the vaccination trends of all the states of the USA. We have forecasted the vaccination trends using machine learning modelling and this website also contains interactive data visualizations that would give more information on the vaccines and it provides information about the distribution, utilization of the distributed vaccines in the United States.

video link: https://youtu.be/Ivnu2FWVckk

Github source code link: https://github.com/Sai-Kumar-Gorre/Web_Mobile_Final_Project

THE STORY

 
• Edward is a 23-year-old college student. He likes to travel all over the 
The USA but due to the pandemic he has stopped travelling and he wanted to 
start travelling once again but he wanted to be travel to the states which 
have high vaccination rates in an order to be safe as the virus is still there 
and mutating and he wanted to see in his intended date to travel what 
would be the vaccination rate of that particular state.



WEBSITE FEATURES

The website contains 3 pages. 
the first page is the home page and next page is the forecasting page and the next one is the visualization page.

This is the website home page 

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/home%20page.png)

Here you can see the navigation bar which would help you direct to the various sections of the website.

when you press on the locator's section of the navigation bar 

* The website has provided the information on the nearest vaccination Center and information to check whether the person can be a vaccinator.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/locators.png)

When you press the information on the navigation bar. you are directed to the information section where you can shown some trustworthy websites on would provide actual information on the covid-19 situation whether it would be vaccines or the death rate or the infections.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/information.png)


when you press on the contact on the navigation bar you would direct to the navigation section where you can write your query or any information you wanted to know. if have also included contact information like phone number and the email id you can reach us there.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/contact.png)

 All of these user queries gets stored in our firebase database.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/firebase.png)

# Forecasting page

You are redirecting to the forecasting page when you go to more and then press the forecasting.

* Website provides the forecast of people fully
vaccinated per hundred for all the states of
the United States.
* Here the user can select the state of his
choice from the dropdown menu and can view
the forecasting.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/forcasting.png)


These data visualizations are created by using Tableau. The Forecasting data generated from the Machine Learning Model is
Loaded and plotted using Line plot.

* We have used the data from the Kaggle data source.


https://www.kaggle.com/paultimothymooney/usa-covid19-vaccinations


* We have used ARIMA( AutoRegressive Integrated Moving Average)  model to generate the forecasting of Fully vaccinated per hundred for the next 90 days for all the states of the United States.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/ml%201.jpg)

* We are saving the generated forecasted data into a CSV file which is then-Fed to Tableau to generate the visualization.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/ml%202.jpg)

On this page, the user can select the state of his choice from the dropdown menu and can view the forecasting.

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/forcasting.png)

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/forcasting%20trend.png)

# Visualization Page

* The user will be provided with various visualizations of the vaccination trends.

* We can get the info of vaccine utilization,  vaccines per hundred, a highest vaccinated state in a visual form.
The user can hover on these visualizations for  the detailed information

Visualizations:

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/visuali1.png)

![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/visualization.png)


![](https://github.com/MuniKanakaSriShaliniChintam/vaccine-trends/blob/main/images/visualizations.png)





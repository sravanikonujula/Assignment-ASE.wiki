## Name: Sravani Konujula
## Class ID: 46

## Given Task

Using Node.js Express Framework, complete the following tasks.

1. Create a Private REST service that is Mashup of at least two public REST services.

2. Use this private web service in your web/mobile/hybrid application

3. Try to use a different web service and create some good use case

4. Application should have good UI/UX.

### Rest Services Mashup Application

This REST Service mashup application is a mashup of two API'S they are as follows:

Clarifai API key will takes the input picture URL and classify it according to the topics related to it such as the image is whether related to humans, sports, personality description and so on as below. First, Change the path to the file you want to run and enter the image Address in the placeholder. click on get tags:

Initial page of the Application.

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest1.JPG]]

After giving the URL into the placeholder

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest2.JPG]]

After clicking the get tags button it will display the image

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest3.JPG]]

Second output:

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest4.JPG]]

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest5.JPG]]

Second REST service:

I have used Uclassify REST services which will analyse the Gender Based on your input. As the output from the above code will return keywords related to the image and this Uclassifier will be analyzing the category whether it is a female or male.

The output from this REST service will be the JSON data and this need to be changed. This can be done by using the additional Plugin " Cross origin resource sharing". We have to enable it and so that we can get the output.

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest7.JPG]]

Second output screen:

[[https://github.com/sravanikonujula/Assignment-ASE/blob/master/Assignment%209/Documentation/Rest8.JPG]]




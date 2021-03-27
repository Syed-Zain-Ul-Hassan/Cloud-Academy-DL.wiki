Welcome to the Cloud-Academy-DL wiki!

Cloud Academy Course Downloader
This is a utility build by @Syed-Zain-Ul-Hassan using Python, Selenium and Tkinter.

How to Use
You need to download this python module and should have all the libraries mentioned in the requirements.txt file.

* Download the python module
* Insatll the required libraries
`pip install beautifulsoup4`
`pip install bs4`
`pip install lxml`
`pip install pyinstaller`
`pip install python-dateutil`
`pip install selenium`
`pip install times2`
`pip install tkintertable`
`pip install urllib3`
`pip install wget`
* Make changes in code where required e.g, the chromedriver.exe path etc.
`chromebrowser = 'YOUR_PATH_OF_EXE_FILE\\chromedriver.exe'`
`parent_path = "WHERE_TO_STORE_COURSE_CONTENT e.g, F:\\cloudAcademy\\"`
* Run the python module.
* A UI program will open and ask you for Email, Password and Course URL. Course URL should be correct and shouldn't contains slash (/) or any space at the end of URL.
![cloudacademy course downloader](https://user-images.githubusercontent.com/37849034/112725861-223a7c00-8f3c-11eb-953d-2eec61c0a809.png)

* Chrome browser will open, and chrome driver will login you with your provided credentials. Then chrome driver will open course and will start downloading the videos.
* Course content will be downloaded in your mentioned folder (specify your target folder in code).
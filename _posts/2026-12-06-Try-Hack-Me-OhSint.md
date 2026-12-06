---
title: "TryHackMe - OhSint"
date: 2026-12-06 10:00:00 +0530
categories: [TryHackMe]   
tags: [OSINT, linux, Information_Gathering, Reconnaissance, ExifTool, Wigle]
image:
  path: /assets/img/headers/TryHackMe-OhSint-Banner.png
---


# TryHackMe - OhSINT

Are you able to use open source intelligence to solve this challenge?

What information can you possibly get with just one image file?

**Note:** This challenge was updated on 2024-02-01. If you are following any older walkthroughs, expect a small change. Additionally, the file is also available on the AttackBox, under the `/Rooms/OhSINT` directory.

![WindowsXP_1551719014755.jpeg](/assets/img/TryHackMe-OhSINT-Photos/WindowsXP_1551719014755.jpeg)

## Task 1

```
1. What is this user's avatar of?
```

1. Now After downloading the file which was given in Tryhackme, I immediately noticed that the photo contained some information through steganography how? I observed the odd purple color standing out in the image, but the first thing I tried is to look for the metadata through online exif tool([https://exif.tools/](https://exif.tools/)) .
    
    ![Screenshot 2026-12-01 at 7.56.42 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_7.56.42_PM.png)
    
2. From the results I’ve got 3 very important clues, the first one is the name which is “OWoodFlint”
3. Now I searched the name with the help of “Yandex” ( A really awesome Internet search tool) I’ve given the name “OWoodflint” and got the results for it.
    
    ![Screenshot 2026-12-01 at 8.24.19 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.24.19_PM.png)
    
4. Although there were many writeups for this challenge but the first thing I noticed is the X website (Formerly Twitter) and clicked on it.
    
    ![Screenshot 2026-12-01 at 8.24.35 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.24.35_PM.png)
    
5. After opening the social media the avatar of the user is a “cat”
    
    ```
    What is this user's avatar of?
    -> Cat
    ```
    
    ```
    2. What city is this person in?
    ```
    
6. Now the the second questions asks which city is this person in, this was pretty simple as well I simply looked at his posts and observed the 1st post which was on March 3rd where he mentioned about is BSSID where this can given to another website called “WIGLE” ([https://wigle.net/search?netid=B4%3A5D%3A50%3AAA%3A86%3A41#](https://wigle.net/search?netid=B4%3A5D%3A50%3AAA%3A86%3A41#))
    
    ![Screenshot 2026-12-01 at 8.34.44 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.34.44_PM.png)
    
7. Giving the BSSID to the website gives the complete information about it, I clicked on the map to reveal the location of it.
    
    ![Screenshot 2026-12-01 at 8.34.51 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.34.51_PM.png)
    
8. There we go, we got the city which is “London”
    
    ```
    2. What city is this person in?
    -> London
    ```
    
    ```
    	3. What is the SSID of the WAP he connected to?
    ```
    
9. Again the information was given in the “WIGLE” website you can see it is “UnileverWiFi”
    
    ![Screenshot 2026-12-01 at 8.34.44 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.34.44_PM%201.png)
    
    ```
    3. What is the SSID of the WAP he connected to?
    -> UnileverWiFi
    ```
    
    ```
    4. What is his personal email address?
    5. What site did you find his email address on?
    ```
    
10. Since the next 2 questions are correlated I’ll answer both of the questions instead of one by one.
11. Now in order to know his personal email address I searched again in Yandex to see more information.
    
    ![Screenshot 2026-12-01 at 8.24.19 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.24.19_PM%201.png)
    
12. Just below the Social media page there is a “Github” Page which I clicked on it and found more information.
    
    ![Screenshot 2026-12-01 at 8.40.59 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_8.40.59_PM.png)
    
13. Well the link went straight to his github repo where is name was mentioned, more over reading the “README” you can that he mentioned is email, and the site he mentioned his email is also known which solves 2 questions in a row.
    
    ```
    4. What is his personal email address?
    -> OWoodflint@gmail.com
    
    5. What site did you find his email address on?
    -> Github
    ```
    
    ```
    6. Where has he gone on holiday?
    ```
    
14. The next is that where has he gone on holiday now from the previous question in the GitHub repo right where the email was mentioned you can see that there is a website given right below the email, so I clicked on the website which lead me to a wordpress website
    
    ![Screenshot 2026-12-01 at 9.09.18 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_9.09.18_PM.png)
    
15. After going to the website, I observed the first thing right in front is that he mentioned that he is in “New York”, hence that solves the question.
    
    ```
    6. Where has he gone on holiday?
    -> New York
    ```
    
    ```
    7. What is the person's password?
    ```
    
16. The next question took a while to solve but the clue was in the website itself.
17. Now when performing pentesting a website the first thing is to look at the source code for any disclosure which I did or you can open the developer tools aswell to look at the source code.
    
    ![Screenshot 2026-12-01 at 9.14.19 PM.png](/assets/img/TryHackMe-OhSINT-Photos/Screenshot_2026-12-01_at_9.14.19_PM.png)
    
18. Now after looking at the source for a couple of minutes I found the password which just below the line “Im in New York….” and it was invisible/hidden in the website but was visible in the source code
    
    ```
    7. What is the person's password?
    -> pennYDr0pper.!
    ```
    

### **Thank You for Reading!**

Thank you for taking the time to read my walkthrough of the **TryHackMe OhSINT** challenge!

This challenge was a great opportunity to explore the practical applications of Open Source Intelligence (OSINT) and understand how seemingly harmless information can be pieced together to uncover a much larger digital footprint.

**Happy Hacking! Stay Curious, Stay Secure.** 🔐

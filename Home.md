# PreReqs
* iMac
* the ability to create an user account and computer search in jamfcloud.

# Instructions
1. Create a Jamf Pro account with read access to **Advanced Computer Searches**
2. Create 4 Computer searches specifying each OS. Notate the ID number in URL. For EOL use less than 10.12
![](https://github.com/buhruce/10-min-jamf-charts/blob/master/images/advancedsearchmojave.png?raw=true)
3. Clone/Download the repository.
4. Edit variables in `search.sh`.
5. In Safari preferences, enable **Show Develop menu in menu bar**.
6. Check **Disable Local File Restrictions**.
7. Open terminal and run `search.sh`
8. Open `index.html` with safari and make it full screen.
9. Display iMac in an area where your CIO walks by.
![](https://github.com/buhruce/10-min-jamf-charts/blob/master/images/imacchart.png?raw=true)

# Caution
* Be aware you have plane text password in your shell script. Do not use an AD account. Limit what your svc account can access. Assume this password will be stolen.
* They way the data is populated, jquery is scraping local files on your account. Typically, letting a website access your local files is *bad*. Step 5 can let bad things happen. Don't browse the net with this iMac.
	
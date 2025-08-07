This is the repo for our RSNA Intracranial Aneurysm Detection Testing and Submission

Link to project overview: https://www.kaggle.com/competitions/rsna-intracranial-aneurysm-detection/overview

Here's what I did to set up my code so far: (I did all this in windows if ur on mac it will be slightly different)
1. Installed latest version of python (we may find later that we need a different version for certain libraries but I'll switch if we do)
2. Created a .venv by going to the top of vscode and clicking and then doing the command >Python: Create Environment... and then chose venv
3. I then opened a new terminal in that venv
4. Then follow the instructions here: https://www.kaggle.com/docs/api#getting-started-installation-&-authentication  What I did next:
    a. In terminal: pip install kaggle
    b. go to ur account tab in kaggle: https://www.kaggle.com/settings/account
    c. generate a new api token
    d. move that downloaded file to C:\Users\<REPLACE_THIS_WITH_YOUR_USER_PFP>\.kaggle
5. In terminal: kaggle competitions download -c rsna-intracranial-aneurysm-detection (this takes a long while, you can check your task manager's network recieving to verify it's actually working because it doesn't print anything, and if it's consistently a lot of Mbps, it is)
6. 

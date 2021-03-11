# Goodle Drive

The Witec account is linked to a google drive, where few things are stored.
- There are several Colab notebooks with several spectrum data as well, for a
Machine Learning project with Daniel Glass
- There is a Database file where information for the temperature app are
stored
In general is a free space to share with the witec users to store common
projects and data.
Heroku and Gihub have been created with this Gmail account.

# Web Applications

All the web application are stored on the Heroku website. At the moment of
writing the web app are:
- https://baseline-remover.herokuapp.com/ that calculates and subtract the
baseline from a spectrum
- https://temperature-analysis-app.herokuapp.com/ given a map scan done
with the Witec, it reconstruct the temperature from the set of spectrum
- https://web-pattern-generator.herokuapp.com/ generate EBL designs
From the website you can remove the app from internet, or restrict the access
credential to a limited number of users.
The server for each app goes into a sleep mode if no one is using the app.
Hence at the first access to the app it may takes a couple of minutes to reboot
the server.

# Github

On Github are stored the source codes of the three apps which are on Heroku as well.
Each of them is written in python and can be run locally without the need of
Heroku.
- To run locally the codes you need Python 3.6 on your PC
- Each repository has a master branch, if you do not find the codes, please
check if you are in the master section or in the main one. The codes are in
the master section!
- Each repository has a requirement.txt file with all the libraries needed for
the application, and the version of them
- Once you have downloaded the codes locally and have installed python
with all the libraries required, open the terminal and navigate where the
codes are
- To start the pattern generator app type in the terminal the following
command:
`Streamlit run pattern_generator_app.py`
- To start the PL temperature app type in the terminal the following
command:
`Streamlit run temperature_web_analysis.py`
- To start the Baseline Remover app type in the terminal the following
command:
`Streamlit run Baseline_remover.py`
- This will open automatically the browser with the application running
locally

# Update a web-app

If you have made any modification to the code and you want to push the
update to the server on Heroku here you can find the workflow for it.
1. You need the Heroku account credential
2. Install heroku CLI (devcenter.heroku.com/articles/heroku-cli)
3. You need the github account credential
4. The github repository needs to be linked to the local code you are working
on, on your computer
5. The folder needs to have the Procfile with the following content:

`web: sh setup.sh && streamlit run aj-stream-app.py`

6. The folder need to have the setup.sh file with the following content:

`mkdir -p ~/.streamlit/`

`echo "\`

`[server]\n\`

`headless = true\n\`

`port = $PORT\n\`

`enableCORS = false\n\`

`\n\`

`" > ~/.streamlit/config.toml`

7. The folder needs to have the requirement.txt file, if the requirement.txt
file is not present, it can be generated with the command line (pip freeze >
requirements.txt). Keep in mind that only the used libraries should be
present in the requirements.txt file.
8. After any update to the code you must commit those to the github
account with the following command lines (be aware of working always on
the master branch):

`git commit -m "comment"`

`git push`

After the github updates you have to load the code on Heroku with the
following command lines:

`Heroku login`

`Git push Heroku master`

10. Heroku checks on the code and publish the new version replacing the
previous one. **You will lose the old version by doing so.**
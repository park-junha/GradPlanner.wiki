To run the application on a local machine, you will need to setup a Python 3 virtual environment and run it through there.

## Running the web app
1. **Make sure your master is up to date:** `git checkout master && git pull`
2. Activate your virtual environment with `source ~/.virtualenv/PlanForGrad/bin/activate`. If you haven't yet created it, see below section.
3. Navigate to your local repository.
4. Run `python3 main.py`
5. Open your browser and navigate to `localhost:5000` on your web browser to access the frontend.

## Setting up the virtual environment
1. Run `mkdir ~/.virtualenv` to make a folder for your environment in your Home directory.
2. Run `python3 -m venv ~/.virtualenv/PlanForGrad` to make the virtual environment. You don't have to name it PlanForGrad.
3. Active it with `source ~/.virtualenv/PlanForGrad/bin/activate`.
4. Navigate to your local repository.
5. Run `pip3 install -r requirements.txt` to install Python dependencies.
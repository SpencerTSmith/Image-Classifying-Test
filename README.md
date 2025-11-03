# Setup Instructions

## Python Packages
You probably want a venv or just use your system pip
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## API Keys
   - Visit https://ai.sooners.us
   - Click Sign up and register with your OU email.
   - After logging in, open Settings → Account → API Keys.
   - Create a new API key and copy it.
   - Create a local env file
   - Create ~/.soonerai.env with:
     ```bash
     SOONERAI_API_KEY=your_key_here
     SOONERAI_BASE_URL=https://ai.sooners.us
     SOONERAI_MODEL=gemma3:4b
     ```

# Running
```bash
python cifar10_classify.py
```
Wait a while, see the image classification as it comes in

# Short Analysis
It seemed to be pretty inaccurate, but it output mis-classifications only when it couldn't map the prediction to our classes. I changed the template code to add add to the bad list if the true_label and pred_label don't match too.

I noticed that it seemed to get better as it went on. It also seemed to be very good at recognizing trucks. It seemed to often mistake frogs for dogs... so I added a prompt to maybe improve that:
```
Please pay special attention to misclassifying things as dogs.
```

It did seem to improve it somewhat, but it was still over-classifying things as dogs. It seems like its quite good at classifying inanimate objects, but not so good at classifying animals.

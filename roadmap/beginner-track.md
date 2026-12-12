# Beginner Track: From Zero to Your First AI/ML Projects

For freshers and career-switchers with little or no coding background. Follow this track first, then move on to the [Python for AI/ML roadmap](python-ai-ml-roadmap.md).

**Time:** about 6–9 months at 8–10 hours a week. Most resources below are free (Coursera courses can usually be audited for free; paid books are marked).

```
Python basics → Git & tools → Math for ML → Data (NumPy, pandas, SQL, charts)
   → Classic ML (scikit-learn) → Deep learning (PyTorch) → LLMs & GenAI apps
   → Portfolio projects → Advanced roadmap
```

---

## Step 1 · Python basics (4–6 weeks)

**Learn:** variables, data types, if/else, loops, functions, lists and dictionaries, files, errors, classes, modules, virtual environments.

**Resources**
- [CS50's Introduction to Programming with Python (Harvard, free)](https://cs50.harvard.edu/python/)
- [Official Python tutorial](https://docs.python.org/3/tutorial/)
- [Automate the Boring Stuff with Python (free online book)](https://automatetheboringstuff.com/)
- [Kaggle Learn: Python](https://www.kaggle.com/learn/python)

**Practice:** 30–50 small problems on HackerRank, LeetCode (easy) or Exercism.

**Mini-project:** a command-line expense tracker that saves to a CSV file.

---

## Step 2 · Tools every developer uses (1–2 weeks, alongside Step 1)

**Learn:** VS Code, the terminal, Git and GitHub, Jupyter notebooks, `uv` or `pip` for packages.

**Resources**
- [GitHub Skills (free, hands-on)](https://skills.github.com/)
- [The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/)
- [Jupyter documentation](https://docs.jupyter.org/)

**Mini-project:** put your Step 1 project on GitHub with a README.

---

## Step 3 · Math for ML (4 weeks, keep it practical)

**Learn:** vectors and matrices, derivatives and the chain rule (for gradient descent), probability, mean/variance/distributions, correlation, hypothesis testing.

**Resources**
- [3Blue1Brown: Essence of Linear Algebra and Essence of Calculus (YouTube)](https://www.3blue1brown.com/)
- [StatQuest with Josh Starmer (YouTube)](https://statquest.org/): statistics and ML concepts explained simply
- [Khan Academy: statistics and probability](https://www.khanacademy.org/math/statistics-probability)
- [Mathematics for Machine Learning (free book)](https://mml-book.github.io/)

You don't need to master all of it before moving on. Come back to it when a topic needs it.

---

## Step 4 · Data skills (6 weeks)

**Learn:** NumPy arrays, pandas DataFrames (filter, group, join, clean), charts with Matplotlib/Seaborn, SQL (SELECT, JOIN, GROUP BY, window functions), exploratory data analysis (EDA).

**Resources**
- [Kaggle Learn: Pandas, Data Visualization, Intro to SQL, Advanced SQL](https://www.kaggle.com/learn)
- [NumPy: learn](https://numpy.org/learn/)
- [pandas: getting started tutorials](https://pandas.pydata.org/docs/getting_started/index.html)
- [SQLBolt (interactive SQL lessons)](https://sqlbolt.com/)
- Book: *Python for Data Analysis* by Wes McKinney ([free online edition](https://wesmckinney.com/book/))

**Practice with this repo:** [Problem 02 (Bellabeat)](../problems/02-bellabeat-marketing-case.md), [Problem 03 (GTA VI)](../problems/03-gta-vi-launch-disclosures.md), [Problem 04 (Europe deprivation)](../problems/04-europe-material-deprivation.md), Level 1 and 2 tasks.

---

## Step 5 · Classic machine learning (6–8 weeks)

**Learn:** train/test split, cross-validation, linear and logistic regression, decision trees, random forests, gradient boosting (XGBoost/LightGBM), k-means clustering, metrics (accuracy, precision/recall, ROC AUC, RMSE), overfitting, feature engineering.

**Resources**
- [Machine Learning Specialization by Andrew Ng (Coursera/DeepLearning.AI)](https://www.coursera.org/specializations/machine-learning-introduction)
- [Kaggle Learn: Intro to ML, Intermediate ML, Feature Engineering](https://www.kaggle.com/learn)
- [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- Book (paid): *Hands-On Machine Learning with Scikit-Learn, Keras and TensorFlow* by Aurélien Géron

**Practice with this repo:** [Problem 01 (employee attrition)](../problems/01-employee-attrition.md), all levels, plus a submission to the Kaggle competition. Then [Problem 07 (hiking survey)](../problems/07-thru-hiking-survey.md).

---

## Step 6 · Deep learning (6–8 weeks)

**Learn:** neural networks, backpropagation, PyTorch tensors and training loops, CNNs for images, embeddings, transfer learning.

**Resources**
- [Practical Deep Learning for Coders (fast.ai, free)](https://course.fast.ai/)
- [PyTorch: Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html)
- [Neural Networks: Zero to Hero by Andrej Karpathy (YouTube)](https://karpathy.ai/zero-to-hero.html): builds neural nets and a GPT from scratch
- [Dive into Deep Learning (free book with code)](https://d2l.ai/)

**Mini-project:** an image classifier for your own photos (e.g. 3–5 product categories), using transfer learning, with a simple Gradio demo.

---

## Step 7 · LLMs and generative AI apps (4–6 weeks)

**Learn:** how transformers and LLMs work (at a high level), prompting, calling an LLM API, embeddings, RAG (retrieval-augmented generation), fine-tuning basics, building a small app.

**Resources**
- [Hugging Face LLM Course (free)](https://huggingface.co/learn)
- [DeepLearning.AI short courses (free)](https://www.deeplearning.ai/short-courses/)
- [Let's build GPT from scratch, Andrej Karpathy (part of Zero to Hero)](https://karpathy.ai/zero-to-hero.html)
- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) and [Gradio quickstart](https://www.gradio.app/guides/quickstart)

**Mini-project:** a "chat with my documents" app over the problem files in this repo (see Stage 6 of the [advanced roadmap](python-ai-ml-roadmap.md)).

---

## Step 8 · Build a portfolio (ongoing)

Aim for **3 solid projects**, each with a clear README, clean code, charts and a short writeup:

1. **Data analysis project:** one of Problems 02–07 in this repo
2. **ML project:** Problem 01 (or a Kaggle Playground competition), end to end
3. **AI app:** your Step 7 RAG app, deployed (e.g. Hugging Face Spaces)

Use [`templates/solution-template.md`](../templates/solution-template.md) for the writeups. Share each project on LinkedIn with one chart and one key learning.

---

## Weekly routine that works

- 5 days × 1.5 hours: course + coding along
- Weekend: 3–4 hours on a project
- Every 2 weeks: push something to GitHub
- Every month: one Kaggle notebook or competition submission

## Common beginner mistakes

- Watching tutorials without coding along. Type every example yourself.
- Trying to master all the math first. Learn it when you need it.
- Jumping to LLMs before learning pandas and basic ML. The basics make everything later easier.
- Copy-pasting AI-generated code you don't understand. Ask the AI to explain it, then rewrite it yourself.

## Next

Done with Step 8? Continue with the [Python for AI/ML roadmap](python-ai-ml-roadmap.md) from Stage 1.

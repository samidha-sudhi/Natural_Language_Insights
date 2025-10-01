
**Natural Language Insights Generator usinh MYSQL DB**

**Objectives:**

●	Build a system which takes natural language as input and generate insights from the data for users across the board without the requirement of writing complex queries and code

●	Build the data pipeline which loads all csv files into SQL DB and utilises LangChain toolkit to connect with the DB

●	Develop a chat based application that has an ability to converse with the user and generate insights on the go using frameworks such as LangChain, streamlit

**Modules:**

a.	app.py - This code sets up a Streamlit web application that interacts with Python and SQL agents for data analysis and visualization. It configures paths and environment variables, initializes session states, defines functions for generating responses based on user inputs, and manages chat interactions with the user through a chat interface that processes and displays messages.

b.	llm_agent.py - This code configures and initializes Python and SQL agents using the LangChain library for executing tasks related to data processing and querying. It sets up SQL database connections, defines custom instructions for handling queries, and provides functions to create language model agents tailored for specific tasks, such as running Python code or executing SQL queries.

c.	helper.py - This code provides two functions for a Streamlit app: display_code_plots extracts Python code from a text block enclosed in triple backticks, and display_text_with_images displays text interspersed with images, ensuring proper formatting by handling and splitting URLs within the text.

**Model**

●	GPT-4 - GPT-4 is a large multimodal model (accepting text or image inputs and outputting text) that can solve difficult problems with greater accuracy than any of our previous model


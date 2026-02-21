# GENAI-Research-Equity-Tool
A ChatBot that takes 3-5 links/reserach articles as an input and the output is based on the articles only - it won’t make things up! 
<img width="1512" height="689" alt="Screenshot 2026-02-21 at 4 38 16 PM" src="https://github.com/user-attachments/assets/826be7e2-78db-4d50-9a87-b60dfe539eb2" />

Why this Project? 
Summarize, process the document and provide answers on that! 

Why this tool not CHATGPT? 
- CHATGPT doesnt have company specific knowledge - comapny should have its own LLM for passing out on secreative articles
- We are just using the OPEN AI base model instead of passing our data to CHATGPT
- CHATGPT isnt free - it charges you + has a limit
  
1. Copy Pasting Articles in CHATGPT is tedious! THey need an aggregate knowledge base 
2. Wordlimit: ChatGPT, specifically using the older GPT-3.5 model, generally caps output at around 4,096 tokens, which roughly translates to 500–1,000 words per response --
3. Sometimes, CHATGPT makes things up .. if you aren't writing that in your prompt, you might get output with a lot of noise!
4. We aren't using chatgpt directly but calling openAI API and there is a cost associated with thousand of tokens (words) usage (Token means words)
   
# Technical Architecture

<img width="752" height="423" alt="Screenshot 2026-02-19 at 12 52 15 PM" src="https://github.com/user-attachments/assets/7ea6a904-99ac-4634-a1db-3f467b98b88b" />
<img width="517" height="423" alt="Screenshot 2026-02-19 at 1 20 15 PM" src="https://github.com/user-attachments/assets/4442e6b4-f47f-430e-96c1-a741db79a925" />
<img width="753" height="423" alt="Screenshot 2026-02-19 at 1 20 36 PM" src="https://github.com/user-attachments/assets/88877595-57c4-483d-beeb-4cc9d0f25a08" />

Instead of asking CHATGPT to read from the entire 3 articles or maybe more - we are doing indexing that is we are asking it to find from the most appropriate chunk (chunk is just a block of text which is relevant where the answer might be present for your given question) that matches to the question based on vector embedding.. it will just read that particular chunk and give you the answer. 

How to find relevant chunks? 
In general google doesnt do ctrl F - calories in apple vs revenue in apple 
It should know one apple is fruit and other is company 
so it finds through context - this is called semantic search!!! 
Similarly, in NLP by semantic search we can find the meaning of the word based on context (in simple terms, based on nearby words) 

For this process, we use word embeddings and a vector database (vector databased allows you to do faster search on a database) 




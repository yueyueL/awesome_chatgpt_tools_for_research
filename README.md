# Awesome ChatGPT for Research
This repo includes ChatGPT tools and papers to use ChatGPT better for our research.

**You are welcome to update and improve this repository!!**

While ChatGPT is a valuable tool for writing, it is essential to adhere to community policies, such as those set forth by the International Conference on Machine Learning (ICML). The Program Chairs for ICML 2023 included the following statement in their Call for Papers:

> Papers that include text generated from a large-scale language model (LLM) such as ChatGPT are prohibited unless the produced text is presented as a part of the paper’s experimental analysis. The Large Language Model (LLM) policy for ICML 2023 prohibits text produced entirely by LLMs (i.e., “generated”).  This does not prohibit authors from using LLMs for editing or polishing author-written text. The LLM policy is largely predicated on the principle of being conservative with respect to guarding against potential issues of using LLMs, including plagiarism. The LLM policy applies to ICML 2023. We expect this policy may evolve in future conferences as we understand LLMs and their impacts on scientific publishing better.

## Awesome papers
- Open AI, [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)
- Bubeck S, Chandrasekaran V, Eldan R, et al. Sparks of Artificial General Intelligence: Early experiments with GPT-4[J]. arXiv preprint arXiv:2303.12712, 2023.

## Awesome research tools 
* [chatpdf](https://www.chatpdf.com/) - chat with any PDF
* [Hammer Scholar](http://hammerscholar.net/) - a brand new Smart Scientific PDF Reader
* [ChatPaper](https://github.com/kaixindelele/ChatPaper) - A tool for paper revise, read, and improvement
* [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.


## Prompts for writing

### Research Prompts Template for researchChatGPT

**Specific Research Field/Topic**
```
You are now acting as an expert in the field of [xxxxxxx]. From a professional point of view, do you think there is any need to modify the above content? Be careful not to modify the whole text, you need to point out the places that need to be modified one by one, and give revision opinions and recommended revision content.
```

**Save the space when the output is so long**
```
xxxxxxx, since your output length is limited, in order to save space, please use ellipses for the parts you do not think need to be modified.
```
**Refine our prompts**
```
"xxxxx" is my prompt, and could you write a better prompt that is more optimal for GPT-4 and would produce better results for GPT-4?
```
**Let ChatGPT provide multiple suggestions**
```
Please provide multiple versions for reference
```

**Revision Guidance**
- **Precision**
  - Description: Enhance clarity and choose more precise words
  - Make content more precise.
- **Brevity**
  - Description: Eliminate unnecessary words and phrases to make sentences clearer and more direct
  - Make content more concise.
- **Objectivity**
  - Description: Present information without personal bias or emotion. Remove subjective language and present information in a neutral way
  - Make content more objective.
- **Coherence**
  - Description: Make sure your sentences are well organized and logical.
  - Make content more coherent.
- **Consistency**
  - Description: Make sure the language and style used in the sentences are consistent with the rest of the paper.
  - Make content more consistent.
- **Academic tone**
  - Description: Use terms and phrases commonly used in academic writing
  - Make content more academic.
- **Formal grammar**
  - Description: Use correct grammar and syntax
  - Use more formal grammar.
- **Nuance**
  - Description: Making a sentence more detailed by using words or phrases to convey a more complex or subtle meaning
  - Make content more nuanced.

- **Levels**:
   - Subtle edits
   - Minor refinements
   - Clarity-focused rephrasing
   - Sentence simplification
   - Grammar and spelling checks
   - Flow and coherence enhancements
   - Style-focused revisions
   - Significant modifications
   - Content restructuring
 
**Revision Prompts**
```
Polish the paragraph above to make it more logical, and academic
```
```
Please help me analyze and optimize the logical structure of this argument to make it more convincing
```

Combined with background knowledge:
```
According to vour knowledge about XXX and XXX, is there a better way to write the above paragraphplease help to revise it so that it can be used in academic papers.
```
```
Now, in order to help me better polish my thesis, I need you to remember the XXX principle: xxxx
```
```
Polish and rewrite the above content to make it more in line with the style of academic papers, and at the same time, it can be more professional. if there are parts that do not conform to facts or logic, please refer to the part of xxxxx for the above content modification.
```

Let ChatGPT continue to write:
```
Based on the knowledge you have mastered about xxxx, polish and continue writing the above content to make the content richer and more complete.
```





### Acting as Grammarly
Please proofread and revise my text for grammar errors. Your task is to provide a detailed review of the text, identifying any grammatical mistakes or awkward phrasing that could be improved. Please make specific suggestions on how to improve the text, including corrections to spelling, punctuation, syntax, and word choice. In your response, please explain why each change is necessary and how it improves the overall quality of the writing. Additionally, please ensure that your feedback is clear and easy to understand so that I can easily implement your suggestions.

### Acting as Quillbot
Your task is to rewrite and paraphrase a section of text for a research paper. The section should be clearly identified, and you should provide an updated version that accurately conveys the same meaning as the original while using different words and sentence structures. Please note that your response should maintain the integrity and accuracy of the original text while providing a fresh perspective on its content. Your rewritten section should be clear, concise, and free from errors or inconsistencies in language use.

### Acting as a Reviewer
Your task is to read and summarize a paper, highlighting its strengths and weaknesses. Your summary should be concise but comprehensive, providing an overview of the key findings, methods used, and conclusions drawn in the paper. In your analysis of the paper's strengths, you should focus on aspects such as clarity of writing, soundness of methodology, relevance of research question or hypothesis, and contribution to existing knowledge in the field. In your analysis of the paper's weaknesses, you should identify any limitations or shortcomings in the study design or execution that may have affected the validity or generalizability of the results. You should also consider potential biases or confounding factors that may have influenced the findings. Please note that your response should be flexible enough to allow for various relevant and creative strengths and weaknesses. However, it should maintain a clear structure and focus on accuracy while encouraging creativity.

### Reply to an Email
Please provide a response to the following email, with the main reply being "xxx". Your response should be professional and courteous, addressing any questions or concerns raised in the original email. Please ensure that your response is clear and concise, avoiding unnecessary information or details. Additionally, please feel free to personalize the response as appropriate, such as including a greeting or thanking the recipient for their message.

### Revising the Text Based on the Comments
Your task is to revise your paper based on the reviewer's comments. Please carefully review the feedback provided by the reviewer and make appropriate changes to your paper, addressing any concerns or issues raised. When revising your paper, please focus on improving clarity, coherence, and organization of ideas. Pay attention to grammar, punctuation, and spelling errors as well. Additionally, ensure that your revised paper meets all requirements and guidelines set forth by the publication or assignment. Please provide a detailed response outlining how you addressed each comment made by the reviewer in a clear and concise manner. Your goal is to demonstrate that you have thoroughly reviewed and considered the feedback provided and have made appropriate revisions accordingly.

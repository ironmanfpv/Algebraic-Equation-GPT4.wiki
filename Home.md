Welcome to the Algebraic-Equation-GPT4 (AEGPT4) wiki!

This project started from a simple question. 

In the age of large language models, could we have an A.I application that help weak Mathematics students with Algebra, by helping them visualize the solution and have the solution (with its relevant sub-pieces of Mathematics) explained step by step to them ?

The idea was to create a web application, independent of device and operating system, with nothing to download and all control over to the user. 
It must be easy to use, multi-modal, so that learners who are inconvenienced with their limbs could have the problem called to the application to solve.
At the time AEGPT4's creation, Speech to Text libraries have matured, LLM were language coherent but fairly incompetent in problem solving when running alone. On the other hand, we have solvers that were very precise in Mathematics syntax, but were cumbersome to use with many operators, functions and symbols which users have to carefully select from a symbol palette. The solution provide by solvers were also generally one tracked. Say for instance, a quadratic equation that was solvable by several approaches, solvers would tend to pick and stick with one only. 

Some solvers accepted file inputs from images but had certain solutions step truncated, only viewable to users who subscribed to their monthly services. There was always something to install, something to download, something to get used to. It was just not streamlined and convenient to use. No apps had text input/camera input and voice transcribe capabilities all in one. The latter being a hard piece to resolve without LLM and voice transcribe transformer. It is therefore reasonable that voice transcribe feature were always left out, from the perspective of compute cost.

Algebraic Equation GPT4 was created to leverage the area where LLM and solvers intersect and fell short. 
It tackled 3 things concurrently successfully:

1. It is a web application, free from the need to download, running only on the user's browser, using only the user's own OPEN AI API Keys.
2. It leverages the power of natural language, simplifies the way we input Math expressions and equation, circumventing the need for most symbols.
3. It is multimodal, capable of reasoning and cross versatile. Users can input equations by text input, camera feed and file or via voice transcribe !

Users do not have to know LaTeX at all, a text-type which is key to the Wolfram Language at the backend of most solvers, but Greek to the layman.
The translation of image to LaTeX is taken care of the LLM called by the web application via a technique called OCR, allowing computers to read handwritten or printed text. 

Leveraging the capability of LLMs, the solving steps are given alongside the algebraic solution, described in clear English, step by step. The solution are also LaTeX post processed, so that it is natural and easy to read and follow. It can be said that the trilemma (inquiry architecture/interface/input mode) of Equation solvers are met by Algebraic Equation GPT4, making it one of the first to attempt a solver via versatile ways. The test is in the trying. Try Algebraic Equation GPT4 today ! 

![img 1](https://github.com/user-attachments/assets/10515c4b-5be9-4a99-894d-5c3f307e735e)

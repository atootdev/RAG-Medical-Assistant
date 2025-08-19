# RAG Medical Assistant

## Introduction
The healthcare industry is rapidly evolving, with professionals facing increasing challenges in managing vast volumes of medical data while delivering accurate and timely diagnoses. The need for quick access to comprehensive, reliable, and up-to-date medical knowledge is critical for improving patient outcomes and ensuring informed decision-making in a fast-paced environment.

Healthcare professionals often encounter information overload, struggling to sift through extensive research and data to create accurate diagnoses and treatment plans. This challenge is amplified by the need for efficiency, particularly in emergencies, where time-sensitive decisions are vital. Furthermore, access to trusted, current medical information from renowned manuals and research papers is essential for maintaining high standards of care.

To address these challenges, healthcare centers can focus on integrating systems that streamline access to medical knowledge, provide tools to support quick decision-making, and enhance efficiency. Leveraging centralized knowledge platforms and ensuring healthcare providers have continuous access to reliable resources can significantly improve patient care and operational effectiveness.

## Objective
As an AI specialist, your task is to develop a RAG-based AI solution using renowned medical manuals to address healthcare challenges. The objective is to **understand** issues like information overload, **apply** AI techniques to streamline decision-making, **analyze** its impact on diagnostics and patient outcomes, **evaluate** its potential to standardize care practices, and **create** a functional prototype demonstrating its feasibility and effectiveness.

## Data Description
The **Merck Manuals** are medical references published by the American pharmaceutical company Merck & Co., that cover a wide range of medical topics, including disorders, tests, diagnoses, and drugs. The manuals have been published since 1899, when Merck & Co. was still a subsidiary of the German company Merck.

The manual is provided as a PDF with over 4,000 pages divided into 23 sections.

## Model Overview
The TheBloke/Llama-2-13B-chat-GGUF model was used for the project. This model was chosen for its smaller size.

## Project Overview
Three distinct approaches were taken to achieve the objective. Each approach needed to answer the same five medical questions and were evaluated for accuracy and efficacy. The first approach was to use each question as a stand alone prompt, becoming the baseline for evaluation. The second approach was to use prompt engineering techniques and the third was to create a RAG system using the Merck Manuals for context retrieval.

### Single Prompt Evaluation:
The model demonstrated the ability to answer each question accurately, however responses were sometimes generalized and not detailed enough to meet the objective.

### Prompt Engineering Evaluation:
System instructions were provided to ensure specific criterias were met, for example the model could only draw from reputable medical sources such as peer-reviewed journals, established clinical guidelines, and authoritative textbooks and needed to cite sources. The responses adhered very closely to instructions. Each response derived from a reputable medical source, sources were cited and checked for accuracy, and format guidelines were followed (concise and actionable).

### RAG System Evaluation:
The RAG system was built by first chunking the pdf using the "cl100k_base" encoder. Chunks were then embedded using the huggingface model "thenlper/gte-large". These were then vectorized into a Chroma DB and similarity retriever was created. A function was then created to use the retriever to fetch document chunks from the DB to provide the model with context and generate a response.

## Conclusion
The RandomForest regression model developed for predicting SuperKart’s sales shows strong performance and provides valuable insights into sales patterns. The model can be used for future sales forecasting, inventory management, and operational decision-making. The business recommendations derived from the model's insights can help SuperKart optimize its sales strategies across different store types, city tiers, and product categories.

## Technologies Used
- **Python**
- **Pandas**
- **Langchain**
- **Llama2**

## License
This project is licensed under the MIT License. See the LICENSE file for more details.

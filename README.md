# Ex.No.6 Development of Python Code Compatible with Multiple AI Tools

**Date:**  17-5-26

**Register No.:**  212223040103

---

# Aim

To write and implement Python code that integrates with multiple AI tools in order to automate interactions with APIs, compare outputs from different AI systems, and generate actionable insights.

---

# AI Tools Required

- OpenAI
- Google Gemini
- Hugging Face
- Python
- VS Code / Jupyter Notebook

---

# Explanation

In this experiment, the **Persona Pattern** is used where the AI model acts as a **Programmer Assistant** for healthcare-related applications. The objective is to generate Python code using multiple AI tools and compare the generated outputs based on quality, readability, efficiency, and usability.

## Selected Application Scenario

### AI-Based Medical Symptom Analyzer

The AI tools are prompted to generate Python code that:

1. Accepts symptoms from the user
2. Compares symptoms with predefined disease data
3. Displays possible diseases
4. Provides health suggestions
5. Uses clean and modular Python code

This experiment demonstrates how multiple AI systems assist developers in:
- Writing code automatically
- Comparing coding styles
- Improving productivity
- Generating better development insights

---

# Prompt Used

```text
Act as an expert Python programmer.
Develop a Python application for a Medical Symptom Analyzer.
The program should:
1. Accept symptoms from the user
2. Compare symptoms with predefined disease data
3. Display possible diseases
4. Provide simple health suggestions
5. Use clean and modular Python code
```

---

# Python Code Generated Using Multiple AI Tools

## 1. Code Generated using OpenAI

```python
symptom_db = {
    "fever": "Flu",
    "cough": "Cold",
    "headache": "Migraine",
    "chest pain": "Heart Disease"
}

symptom = input("Enter symptom: ").lower()

if symptom in symptom_db:
    print("Possible Disease:", symptom_db[symptom])
else:
    print("Disease not found")

print("Suggestion: Consult a doctor if symptoms persist.")
```

---

## 2. Code Generated using Google Gemini

```python
diseases = {
    "fever": ("Flu", "Take rest and stay hydrated"),
    "cough": ("Cold", "Drink warm fluids"),
    "headache": ("Migraine", "Avoid stress and rest"),
    "chest pain": ("Heart Disease", "Seek immediate medical attention")
}

symptom = input("Enter your symptom: ").lower()

if symptom in diseases:
    disease, advice = diseases[symptom]
    print("Possible Disease:", disease)
    print("Advice:", advice)
else:
    print("No matching disease found")
```

---

## 3. Code Generated using Hugging Face

```python
symptoms = ["fever", "cough", "headache"]
disease = ["Flu", "Cold", "Migraine"]

user_input = input("Enter symptom: ")

for i in range(len(symptoms)):
    if user_input == symptoms[i]:
        print("Possible Disease:", disease[i])
        break
else:
    print("No disease matched")
```

---

# Comparative Analysis

| Feature | OpenAI | Gemini | Hugging Face |
|---|---|---|---|
| Code Readability | High | Very High | Medium |
| Modular Structure | Good | Excellent | Basic |
| Suggestions Included | Yes | Yes | No |
| User Friendliness | Good | Excellent | Moderate |
| Error Handling | Basic | Better | Minimal |
| Code Efficiency | Good | Good | Average |

---

# Analysis and Discussion

- **OpenAI** generated clean and beginner-friendly Python code with readable syntax.
- **Google Gemini** produced detailed outputs including health suggestions and practical implementation.
- **Hugging Face** generated simple logic-based code suitable for beginners.

## Observations

- Gemini produced the most feature-rich solution.
- OpenAI balanced simplicity and readability effectively.
- Hugging Face provided lightweight and easy-to-understand code.

This experiment proves that integrating multiple AI tools helps developers compare solutions and choose the best implementation based on project requirements.

---

# Conclusion

The experiment successfully demonstrated the development of Python code compatible with multiple AI tools. Different AI systems generated different coding approaches for the same healthcare application scenario. By comparing outputs, developers can analyze efficiency, readability, modularity, and practical usability to improve software development workflows.

---

# Result

The corresponding prompt was executed successfully using multiple AI tools, and the generated Python codes were analyzed and compared successfully.

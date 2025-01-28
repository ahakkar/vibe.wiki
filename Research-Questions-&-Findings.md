# Research Questions for Local Voice Assistant Development

This page serves as a repository for research findings related to developing a local voice assistant with TTS, STT, and an LLM that runs on edge hardware, supports Finnish, and is capable of learning. Feel free to use these questions as a framework to document and organize knowledge.

---

## Existing Work
- Have similar projects been done by others? 
> https://github.com/Picovoice/picovoice
- What are the key lessons from existing open-source or commercial voice assistants, particularly those designed for edge devices?
- How have others approached supporting languages like Finnish, and what challenges have they encountered?

---

## Model Performance
- What are the best-performing LLMs, STT, and TTS systems in English?
- What Finnish language models exist for tasks like LLM, STT, and TTS?
- What STT and TTS systems currently support Finnish, and how do they perform compared to English systems?
- How well do these systems handle accents, dialects, or colloquial variations of Finnish?
- How can performance be measured and compared across different languages, including Finnish?
- Are there Finnish-specific benchmarks or datasets to evaluate these components?

---

## Learning and Adaptation
- In what ways can learning be implemented in an LLM, and what challenges arise when doing so?
- What are the most effective approaches for allowing an LLM to learn and adapt over time?
- How can an LLM better understand accents and dialects? 
  - Is fine-tuning with accent-specific data a feasible approach?
  - What alternatives exist for improving accent recognition without extensive fine-tuning?
- How can learning and adaptation be implemented efficiently on an edge device like a Raspberry Pi?
- How can the learning capability of the system be evaluated over time?
- Is it possible to limit a LLM to a small set of domain-specific data?

---

## Edge Device Optimization
- What are the key challenges and solutions for running LLMs, STT, and TTS on an edge device like the Raspberry Pi 5?
- What optimization techniques (e.g., quantization, pruning, distillation) are most effective for reducing model size and resource usage without significant loss of accuracy?
- How can models be made smaller while maintaining acceptable levels of accuracy and performance for Finnish?
- What frameworks and tools are best suited for optimizing machine learning models on edge devices?

---

## Usability and User Experience
- What criteria should be used to evaluate the usability of a voice assistant, particularly one designed for local operation on an edge device?
- How can user interactions with the system (e.g., latency, response accuracy, conversational flow) be optimized?
- How should the system handle errors (e.g., misheard commands, misunderstood accents) to provide a better user experience?
- What factors influence the naturalness and intelligibility of Finnish TTS voices?
- How can privacy and security concerns be addressed while supporting features like learning and personalization?

---

## Multilingual and Translation Feasibility
- How feasible is it to use an English-trained LLM with a Finnish translation layer for input and output?
- What are the trade-offs of using translation versus fine-tuning the LLM directly on Finnish?
- How would a translation-based approach affect latency, accuracy, and user experience in real-time conversations?
- Are there successful examples of using multilingual systems to support low-resource languages like Finnish?

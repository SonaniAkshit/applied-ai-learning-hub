# PyTorch Essentials for Applied AI & GenAI — 3-Day Study Map

This study map covers core PyTorch foundations—tensors, autograd, standard training structure, `nn.Module`, batched data loading, a baseline ANN, and GPU execution—in a focused 3-day track tailored for Applied AI and GenAI engineering. It uses the reference playlist (`[https://www.youtube.com/watch?v=QZsguRbcOBM&list=PLKnIA16_Rmvboy8bmDCjwNHgTaYH2puK7](https://www.youtube.com/watch?v=QZsguRbcOBM&list=PLKnIA16_Rmvboy8bmDCjwNHgTaYH2puK7)`) and keeps the scope concise so you can move swiftly into embeddings, RAG, agents, APIs, and applied projects.

---

## 1. Day 1 — Core Tensors & Autograd Basics

* **Lesson 01 — Introduction to PyTorch:** Understand PyTorch's role in tensor computation and neural network workflows and verify your execution environment.
* **Lesson 02 — Tensors in PyTorch:** Work with tensors, shapes/dimensions, data types, device placement, and core tensor operations.
* **Lesson 03 — PyTorch Autograd:** Build a practical grasp of automatic differentiation and gradient tracking without getting bogged down in manual calculus derivations.

---

## 2. Day 2 — Model Definitions, Training Loop & Data Loading

* **Lesson 04 — PyTorch Training Pipeline:** Follow the standard structure of a training workflow (forward pass, loss calculation, backward pass, parameter updates, and loop organization).
* **Lesson 05 — PyTorch `nn.Module`:** Define reusable neural network layers and architectures cleanly by subclassing `nn.Module`.
* **Lesson 06 — Dataset & DataLoader Class:** Organize datasets and serve mini-batches efficiently with shuffling and batching controls.

---

## 3. Day 3 — End-to-End ANN & GPU Execution

* **Lesson 07 — Building an ANN using PyTorch:** Assemble and run a complete baseline Artificial Neural Network from data preparation through model training and evaluation.
* **Lesson 08 — Neural Network Training on GPU:** Move models and tensors to GPU (`cuda`) when available and understand basic device management.

---

## 4. Scope & Skipped Topics for GenAI Focus

* **Lessons 09 & 10 (Optimization & Optuna):** Skip deep hyperparameter tuning and Optuna workflows for now so you stay focused on core LLM, RAG, and agent engineering.
* **Lesson 11 (CNN in PyTorch):** Skip image-specific convolutional architectures since your primary focus is text, embeddings, LLMs, and agentic systems.
* **Lesson 12 (Transfer Learning):** Optional to skip here if you have already covered transfer learning and fine-tuning concepts in your Deep Learning study map.
* **Lessons 13 & 14 (RNN QA & LSTM Next Word Predictor):** Skip legacy RNN/LSTM sequence implementations in favor of modern Transformer and LLM tooling.

---

## Practical Tips & Best Practices

* **Focus on Code Structure and Hands-On Execution:** Run the first 8 lessons in a notebook or script environment to understand tensor shapes, `nn.Module` structure, batching with `DataLoader`, and device placement rather than memorizing every detail.
* **Always Track Tensor Shapes and Devices:** Check `.shape` and `.device` frequently during debugging so shape mismatches or CPU/GPU device conflicts are caught immediately.
* **Keep the Training Loop Step Order Clear:** Remember the standard sequence inside a training step—forward pass, loss computation, clearing old gradients (`optimizer.zero_grad()`), backward pass (`loss.backward()`), and optimizer step (`optimizer.step()`).
* **Treat PyTorch Here as a Practical Foundation, Not a Detour:** Use this focused 3-day pass as a solid mental model for tensors, GPU execution, and PyTorch-backed models (such as Hugging Face Transformers or embeddings), then transition into RAG, vector search, agents, APIs, and projects.
* **Save Clean Reference Snippets:** Keep concise, runnable code examples in your learning repository so you can revisit core PyTorch patterns quickly whenever needed.
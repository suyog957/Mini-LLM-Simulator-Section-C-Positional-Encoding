# 📐 Section C: Positional Encoding in Transformers

## Overview

Transformers don't inherently know the order of tokens. To fix this, we inject **positional information** into the model using **Positional Encodings (PE)**.

This section explores:
- Sinusoidal positional encodings (used in the original Transformer paper)
- Why positional information matters
- Visualization of encoding curves
- How positional encoding is added to embeddings

---

## 🔢 Key Concepts

- **Order Matters:** The meaning of a sentence changes if word order is changed.
- **Sine and Cosine Functions:** Used to represent token position with continuous signals.
- **Why Sinusoidal?** It allows extrapolation to unseen sequence lengths, unlike fixed learned embeddings.

---

## 📊 Visualizations Included

- Sinusoidal curves across token positions.
- Heatmaps comparing raw token embeddings vs. embeddings + positional encoding.

---

## 📎 Code Summary

- Generates a sinusoidal PE matrix of shape `[sequence_length x embedding_dim]`.
- Alternates sine for even dims and cosine for odd dims.
- Adds PE to random token embeddings and visualizes before/after.

---

## 🧪 Output Example

- **Line Plot:** Sinusoidal encoding curves for the first few dimensions.
- **Heatmaps:** Token embeddings before and after positional encoding.

---

## 🔁 Try This

- Vary `embedding_dim` (try 64 or 128).
- Change `sequence_length` to simulate longer inputs.
- Swap sinusoidal encoding with learned `nn.Embedding`.

---

## 🧠 Why It Matters

Without positional encoding, a Transformer would treat:
> "cat sat on mat"  
> and  
> "mat sat on cat"  
as equivalent — clearly wrong.

Sinusoidal PE helps maintain word order context even in a self-attention model.

---

## 📌 Tags

`#Transformers` `#PositionalEncoding` `#DeepLearning` `#Attention` `#NLP`

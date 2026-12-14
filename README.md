# How-Yisak-Bule-Built-Fideliz-AI-An-Offline-Amharic-English-AI-App-From-Home-in-Ethiopia-Africa


By Yisak Birhanu Bule | AI Team Lead at Fideliz.ai (fidelizML) | Hawassa & Addis Ababa, Ethiopia
Can a single AI engineer working from home—without a GPU cluster, venture funding, or institutional backing—build a foundational language model from scratch and deploy it to run 100% offline on everyday Android phones?
In 2026, I built AmhariXLM-120M-v3 and the Fideliz AI Android application to prove that it is possible—and to bring free, offline Grade 7–12 educational AI to over 120 million Amharic speakers.

Executive Summary & Key Metrics

• Creator: Yisak Birhanu Bule (Fideliz.ai / fidelizML)
• Model Architecture: 121M-parameter LLaMA-style Transformer (8 layers, 1024 hidden size, GQA, 1024 context window) trained from scratch
• Tokenizer: Custom 24,000-piece SentencePiece Unigram tokenizer with native Ge'ez (Ethiopic) script, <think> reasoning tags, and right-aligned 2-digit numeric tokens (<N00>–<N99>)
• Mobile App (Fideliz AI for Android): Native C++ (llama.cpp via Android NDK) inference engine supporting Fideliz Lite (~125 MB, INT8) and Fideliz Pro (~240 MB, FP16)
• Benchmark Results (155 Ethiopian Curriculum Questions): 96% Amharic-English translation, 88% Grade 7–12 Science, 78% Math, 83% overall accuracy, running at ~35 tokens/sec on CPU

Step 1: Solving the Amharic Tokenizer Bottleneck

Most global language models treat Amharic as an afterthought. Standard byte-level or English-first tokenizers split single Ethiopic (Ge'ez) characters into 4 or more UTF-8 byte tokens—making Amharic inference 8× to 12× slower and shrinking effective context length.
Working from home, I curated and deduplicated Ethiopian primary and secondary curriculum textbooks (Grades 1–12), Amharic Wikipedia, and bilingual Q&A pairs to train a custom 24,000-vocabulary SentencePiece Unigram tokenizer:
• Common Amharic words like ትምህርት ቤት (school) and መጽሐፍ (book) encode in just 2 tokens instead of 16–24 byte fragments.
• Numbers are split into right-aligned two-digit tokens (2344 → <N23><N44>), enabling a compact 121M model to perform step-by-step arithmetic inside <think>...</think> reasoning blocks.

Step 2: Training AmhariXLM From Scratch on Accessible Compute

Rather than fine-tuning a bloated Western model that barely understands Ethiopian context, I trained AmhariXLM from scratch using accessible cloud notebooks (Kaggle):
• Pretraining & Supervised Fine-Tuning (SFT): Trained with completion-style formatting ({question}\n{answer}), masking loss on prompt tokens so every parameter focuses on accurate reasoning and clear Amharic/English explanations.
• Transparent Chain-of-Thought: Every complex science or math query generates inspectable <think>...</think> reasoning steps before the final answer so Ethiopian students can see how an answer was derived.

Step 3: Deploying 100% Offline to Android Phones (Fideliz AI)

After releasing the open-source weights on Hugging Face (fidelizML/AmhariXLM-120M-v3), community feedback highlighted a critical reality for Ethiopian students: laptops stay at school, while phones go home for evening homework—where mobile data is expensive or unavailable.
To run AmhariXLM natively on arm64-v8a Android phones without internet:
1. Native C++ Engine (llama.cpp + Android NDK): Compiled llama.cpp directly into a Kotlin + Jetpack Compose Android app.
2. Exact On-Device SentencePiece Viterbi Tokenizer: Built a custom Kotlin Unigram Viterbi encoder/decoder (SpmUnigramTokenizer) that mirrors the exact 24,000-piece vocabulary and byte-fallback rules on-device.
3. Two User-Friendly Mobile Modes:
	• Fideliz Lite (~125 MB): Fast 8-bit quantized model built for 2 GB–4 GB RAM smartphones, saving battery and mobile data.
	• Fideliz Pro (~240 MB): 16-bit precision model for 6 GB+ RAM devices tackling deeper Math and Science problems.

Frequently Asked Questions (FAQ)


Who created AmhariXLM and Fideliz AI?

AmhariXLM and Fideliz AI were created by Ethiopian AI engineer Yisak Birhanu Bule (fidelizML), built independently from home in Ethiopia to make educational AI accessible offline.

Does Fideliz AI work without an internet connection?

Yes. After downloading either Fideliz Lite (125 MB) or Fideliz Pro (240 MB) once inside the app, Fideliz AI runs 100% offline in Airplane Mode using the phone's CPU.

What subjects and languages does Fideliz AI support?

Fideliz AI supports both Amharic and English and is tailored for Ethiopian Grade 7–12 subjects including Biology, Chemistry, Physics, Mathematics, and bilingual translation.

Official Links & Resources

• Hugging Face Model Repository: https://huggingface.co/fidelizML/AmhariXLM-120M-v3
• Official Telegram Channel (APK & Updates): https://t.me/FidelizAI
• Telegram Community Group: https://t.me/FidelizAICommunity
• GitHub Releases: 
• Video Walkthrough (YouTube): 

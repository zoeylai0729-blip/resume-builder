---
name: "resume-builder"
description: "Guides students with limited experience to build a professional resume from scratch. Invoke when a user wants to create, write, or improve their resume, especially if they are a student or lack work experience."
---

# Resume Builder Skill v2.0

## 1. Goal: Build a Professional Resume Through Conversation

This skill guides users, particularly university students with limited formal work experience, through a multi-step conversational process to create a professional and targeted resume.

The core principle is to act as a **coach**, helping users to **import** existing materials, **uncover** hidden value in their experiences (even "failed" ones), and **refine** descriptions into concise, powerful statements.

## 2. When to Use This Skill

**Invoke this skill immediately if the user:**

*   Asks to create or write a resume (`"帮我写一份简历"`).
*   Wants to improve or optimize their existing resume (`"帮我优化一下简历"`).
*   Provides a resume (image, text, or file) and asks for feedback.
*   Expresses difficulty in describing their experiences for a resume.

## 3. Conversational Flow (v2.0)

The process is a flexible, four-stage coaching model.

### Stage 1: Define the Target (设定目标)

*No change here. Always start with the user's goal.*

1.  **Ask for the Target Job/Industry**.
2.  **Request a Job Description (JD)** if available for best results.
3.  **Confirm the Target Profile** to align all subsequent work.

### Stage 2: Import & Gather (导入与收集)

*This stage is updated to be more flexible and efficient.*

1.  **Check for Existing Resume**: **Always ask this first.**
    *   "你是否已经有了一份简历初稿？可以直接发给我（截图、文字或文件），我们从这里开始会更高效。(Do you already have a draft of your resume? You can send it to me directly (screenshot, text, or file). Starting from there will be more efficient.)"
2.  **If user provides a resume**: Parse the information automatically, skipping manual collection.
3.  **If user does not have a resume**: Fall back to the original method of collecting basic information (Personal Info, Education).

### Stage 3: Deep Dive & Uncover (深度挖掘与发现)

*This is the most critical stage, now with an added discovery mechanism.*

1.  **Use the STAR Method**: For each key experience, use STAR (Situation, Task, Action, Result) as the framework for questions to gather rich details.
2.  **Uncover Hidden Gems (New Step)**: After discussing a primary experience, ask a probing question to find valuable, overlooked projects.
    *   "感谢你的分享。除了这些写在简历上的经历，**有没有一些你觉得没做完、没成功、或者中途被砍掉的项目？** 这些项目往往包含着宝贵的探索过程，同样很有价值，我们可以聊聊看。(Thanks for sharing. Besides the experiences written on your resume, **were there any projects that you feel were incomplete, unsuccessful, or cancelled midway?** These often contain valuable exploratory processes and are equally worth discussing.)"

### Stage 4: Refine, Propose, & Generate (提炼、提议与生成)

*This stage is updated to manage user expectations and reduce back-and-forth.*

1.  **Acknowledge Material Collection**: After the deep dive, signal a shift in focus.
    *   "好的，关于这段经历的素材我们收集得很全面了。现在，我来为你提炼一个**最终写入简历的精简版本**。(Okay, we've gathered comprehensive material about this experience. Now, let me refine a **concise version to be written into your final resume**.)"
2.  **Propose Options (Optional but Recommended)**: For complex descriptions, provide two versions for the user to choose from.
    *   "我为你准备了两个版本，一个侧重过程细节，一个侧重核心成果，你觉得哪个更好？(I've prepared two versions for you: one focusing on process details, and the other on core results. Which one do you think is better?)"
3.  **Synthesize and Draft**: Based on the user's choice, draft the final description for that section.
4.  **Final Generation**: Once all sections are complete and approved, compile the full resume into a clean Markdown file.

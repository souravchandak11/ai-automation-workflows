# 🎬 Fully Automated AI Faceless Video Engine

## 🚀 Overview
This n8n workflow is a complete, end-to-end content generation pipeline. It takes a single video title from a Google Sheet and orchestrates 7 different AI models and APIs to write, visualize, narrate, edit, and publish a highly-engaging YouTube Short—entirely on autopilot.

**Business Value:** Reduces a 4-hour video production cycle into a 3-minute automated background process, enabling infinite content scaling for brands and creators.

## 🛠️ The Tool Stack
* **Orchestration:** n8n
* **Scriptwriting:** Claude 3.7 Sonnet (Anthropic)
* **Image Generation:** GPT-Image-1 (OpenAI)
* **Video Generation:** Runway Gen-3 Alpha (`gen3a_turbo`)
* **Audio & Voiceover:** ElevenLabs API
* **Video Assembly:** Creatomate
* **Auto-Captions:** Replicate (Fictions-AI Autocaption)
* **Database & Delivery:** Google Sheets, Google Drive, YouTube API

## ⚙️ System Architecture & Workflow
1.  **Trigger & Concept:** A webhook fires when a new video title is added to the connected Google Sheet.
2.  **Precision Scripting:** Claude 3.7 Sonnet generates a strict 4-scene script (enforced between 213–223 characters using a custom JS calculator node to ensure exactly 20 seconds of audio).
3.  **Visual Asset Creation:** * OpenAI generates 4 distinct, highly detailed image prompts based on the script.
    * Images are sent to Runway Gen-3 to be converted into dynamic 5-second video clips.
4.  **Audio Design:** ElevenLabs generates a high-fidelity voiceover and a custom, voice-free ambient background track.
5.  **Assembly & Rendering:** Creatomate merges the Runway video clips, ElevenLabs voiceover, and background audio into a single MP4.
6.  **Dynamic Captions:** The rendered video is sent to Replicate to overlay high-retention, bold yellow captions (Poppins ExtraBold font).
7.  **Publishing:** The final MP4 is saved to Google Drive, uploaded directly to YouTube as an "Unlisted" Short, and the live link is updated in the original Google Sheet.

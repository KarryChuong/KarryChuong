<div align="center">

# Hi, I'm Karry 👋

### Bùi Huy Chương · CS @ UIT (VNU-HCM) · Ho Chi Minh City VN

<a href="https://github.com/KarryChuong">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=F75C7E&center=true&vCenter=true&width=620&lines=Computer+Vision+enthusiast+%F0%9F%91%81%EF%B8%8F;Teaching+models+to+see+what's+hidden+%F0%9F%AB%A3;Occlusion%3F+I'll+paint+it+back+%F0%9F%8E%A8;Building+multi-agent+systems+%F0%9F%A4%96" alt="Typing SVG" />
</a>

<p>
  <a href="https://www.facebook.com/karry.chuong.1602/"><img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" /></a>
  <a href="https://www.instagram.com/karrychuong/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
  <a href="https://x.com/KarryC_1602"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=KarryChuong&style=for-the-badge&color=F75C7E&label=PROFILE+VIEWS" />
</p>

</div>

---

## 🧠 About me

```python
class Karry:
    def __init__(self):
        self.role      = "Final-year CS undergrad @ UIT"
        self.passion   = ["Computer Vision",
                          "Multi-Agent Systems",
                          "Recommender Systems for Trading"]
        self.curious   = ["Information Retrieval",
                          "How LLMs actually 'think' 🤔",
                          "Why LLMs hallucinate (and how to stop them) 👻"]
        self.hobby     = "Robot vision — giving robots eyes to see and hands to act in the real world 🦾👀"
        self.gpu       = {"Kaggle": "30h/week, spent in 3 days 💸",
                          "Colab":  "disconnects right before the last epoch 🙃"}
        self.motto     = "If the model can't see it, make it imagine it."

    def current_goal(self):
        return "Publish my first research paper at a top venue 🎯"
```

---

## 🌟 Featured project

### 🫣 Amodal Appearance Completion — a lighter remake of a CVPR 2025 paper

> *Humans can guess what's behind an obstacle. Can a model do the same?*

Given an object that is partly hidden by something else, the model **removes the occluder and paints back the hidden part** of the object.

<p>
  <a href="https://arxiv.org/abs/2411.13019"><img src="https://img.shields.io/badge/📄_Paper-CVPR_2025-B31B1B?style=flat-square" /></a>
  <a href="https://github.com/saraao/amodal"><img src="https://img.shields.io/badge/💻_Original_code-saraao%2Famodal-181717?style=flat-square&logo=github" /></a>
  <img src="https://img.shields.io/badge/👥_Course-CS331_Advanced_CV-0B6E4F?style=flat-square" />
</p>

**What I changed** (built on *Open-World Amodal Appearance Completion*, CVPR 2025):
- ✂️ **Dropped heavy models** such as LISA and LaMa to cut GPU and compute cost
- 🧭 **Dynamic negative prompts** so the diffusion model stops redrawing the occluder
- ⚖️ **Trade-off:** the pipeline now needs the target object's label as input, so it is narrower than the fully open-world original

**Result** — target: *dog bed*, occluder: *the dog* 🐶

<table>
  <tr>
    <th align="center">Input + occluded region</th>
    <th align="center">Visible part</th>
    <th align="center">Baseline</th>
    <th align="center">Mine ✅</th>
  </tr>
  <tr>
    <td><img src="assets/amodal/input.jpg" width="200" /></td>
    <td><img src="assets/amodal/visible.jpg" width="200" /></td>
    <td><img src="assets/amodal/baseline.jpg" width="200" /></td>
    <td><img src="assets/amodal/ours.jpg" width="200" /></td>
  </tr>
</table>

<sub>The baseline paints the dog right back in 🙈 — my version gives you a clean, empty dog bed.</sub>

`PyTorch` · `Diffusion inpainting` · `Amodal completion`

---

## 🚀 Other projects

#### 👁️ Vision & Multimodal Retrieval

| Project | What it does | Stack |
|---|---|---|
| [**CS232-UIT-place-retrieval**](https://github.com/KarryChuong/CS232-UIT-place-retrieval) | Show it a photo of a UIT campus spot → it finds other photos of the same place. Classic SIFT vs DINOv2 deep features, on a dataset I shot myself 📸 | Python · OpenCV · DINOv2 |
| [**CS336-DaLat-checkin-retrieval**](https://github.com/KarryChuong/CS336-DaLat-checkin-retrieval) | Describe a Đà Lạt check-in spot in words → get the matching photo. BM25 on captions vs CLIP 🌲 | Python · CLIP · BM25 |
| [**CS336-AIC-2024**](https://github.com/KarryChuong/CS336-AIC-2024) | Interactive video search for HCMC AI Challenge 2024 — find a scene in ~225 hours of video from a text, image or clip query, then submit to DRES 🎬 | Python · CLIP ViT-B/32 · NumPy |

#### 🧠 Retrieval & Knowledge Systems

| Project | What it does | Stack |
|---|---|---|
| [**CS419-IR-QuDAR-replication**](https://github.com/KarryChuong/CS419-IR-QuDAR-replication) | Replicates QuDAR (hybrid sparse/dense retrieval + LLM query expansion) on BEIR, then learns per-query fusion weights 🔍 | Python · BM25 · Dense retrieval · LightGBM |
| [**CS217-RuleBase-Consistency**](https://github.com/KarryChuong/CS217-RuleBase-Consistency) | Optimizes rule-based knowledge bases — finds contradictory rules and inference loops before they bite 🔁 | Python |
| [**CS217-Math-Chemistry-Homework**](https://github.com/KarryChuong/CS217-Math-Chemistry-Homework) | Two small knowledge-based solvers *(team work)*: a computational network that derives unknown triangle elements from known ones 📐, and a reaction planner that finds how to make target chemicals from given ones ⚗️ | Python |

#### 🧮 Web Tools

| Project | What it does | Stack |
|---|---|---|
| [**linear-programming-visualizer**](https://github.com/KarryChuong/linear-programming-visualizer) · [**▶ Live demo**](https://linear-programming-visualizer.netlify.app/) | Solves linear programs step by step — graphical method for 2 variables, Fourier–Motzkin elimination for more — with plots and PDF export 📈 | JavaScript · Plotly.js · HTML/CSS |
| [**Physiology-quiz-tool**](https://github.com/KarryChuong/Physiology-quiz-tool) | A quiz web app I built to help a friend review for their Physiology exam — because good friends ship study tools 🫀 | HTML · JavaScript |

---

## 🔭 Currently tinkering with

- 👁️ Pushing the amodal completion pipeline further
- 🤖 **Agent Lab** — one LLM plans & reviews, others execute, with a live dashboard of who's doing what
- 📈 **Crypto decision-support agents** — data, analysis and debate agents on a terminal-style dashboard *(decision support, not a money printer)*

---

## 🛠️ Tech stack

**Languages**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
<img src="https://img.shields.io/badge/Typst-239DAD?style=flat-square&logo=typst&logoColor=white" />

**Computer Vision & ML**
<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/Diffusers-FF6F00?style=flat-square" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" />

**Tools & Compute**
<br/>
<img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" />
<img src="https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" />

---

## 📊 GitHub stats

<div align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=KarryChuong&theme=radical" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=KarryChuong&theme=radical" />
  <br/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=KarryChuong&theme=radical&hide_border=true" />
</div>

---

## 🎲 Random dev quote

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical" />
</div>

---

<div align="center">

**🤝 Open to research collaborations in Computer Vision — feel free to reach out!**

<sub>⚡ Fueled by cà phê đen đá không đường and free-tier GPUs ⚡</sub>

</div>

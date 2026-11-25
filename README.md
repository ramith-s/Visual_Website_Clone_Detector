# 🔍 Visual Website Clone Detector

A Python cybersecurity tool that detects **phishing websites that visually clone legitimate sites**. Instead of relying only on URLs or blocklists, it compares how a suspicious page *looks* against the real one.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)

---

## ❓ Why

Phishing pages often copy the exact layout, colours and logos of a trusted website, so they can slip past checks that only look at the URL or the page text. Comparing pages visually catches clones even when the domain and markup are different.

## ⚙️ How it works

1. **Capture**: Selenium opens the suspicious site and the legitimate site and takes screenshots of each.
2. **Preprocess**: the screenshots are resized and normalised so they can be compared fairly.
3. **Compare**: OpenCV and SSIM (Structural Similarity Index) measure how visually similar the two pages are.
4. **Classify**: each scanned site is given a risk level based on its similarity score, with the visual differences highlighted for review.
5. **Track**: scan history and reports are kept so results can be reviewed over time.

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| Language | Python |
| Browser automation | Selenium |
| Image processing | OpenCV |
| Similarity metric | SSIM (Structural Similarity Index) |

## 👤 Author

**Ramith S**, B.E. Computer Engineering, JCT Institutions, Coimbatore
[GitHub](https://github.com/ramith-s) · [LinkedIn](https://www.linkedin.com/in/ramith-s-025bb3397)

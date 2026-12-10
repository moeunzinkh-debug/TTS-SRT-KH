# TTS-SRT-KH · SRT Smart Voice Studio

បម្លែងអត្ថបទខ្មែរ ឬ SRT ទៅជា MP3 ដោយប្រើ Microsoft Edge TTS សំឡេង **Piseth** និង **Sreymom**។ អាចកំណត់ល្បឿន និង pitch សម្រាប់សំឡេងគោល ឬសម្រាប់ tag នីមួយៗ។

ចុច **⚙️** នៅចុងជួរអត្ថបទ ដើម្បីកំណត់ល្បឿន និង pitch សម្រាប់ជួរនោះ។ ការកំណត់នេះមានអាទិភាពលើ Auto Speed ហើយអាចត្រឡប់ទៅតម្លៃគោល ឬ tag បាន។

**ដែនកំណត់៖** អត្ថបទអតិបរមា **1,000,000 តួអក្សរ** និងផ្នែកសំឡេង (voice segments) អតិបរមា 6,000 ក្នុងមួយដង។ **SRT រហូតដល់ 5,000 ជួរ** ផលិតបានក្នុងដងតែមួយ — ទោះបីបើក Auto Speed ឬផ្លាស់ប្តូរ Piseth/Sreymom / កំណត់ល្បឿន-pitch តាមជួរ ក៏មិនរាំងដែរ (5,000 ជួរផ្លាស់សំឡេងរាល់ជួរ = 5,000 ផ្នែក < ដែន 6,000)។ SRT ធម្មតា 124 ជួរ (រួមទាំងបើក Auto Speed ឬផ្លាស់ប្តូរ Piseth/Sreymom តាមជួរ) ផលិតបានក្នុងដងតែមួយ។ ចំណាំ៖ អត្ថបទវែងខ្លាំង (រាប់សែនតួអក្សរ) នឹងផលិត MP3 ធំ និងយូរ — ដើម្បីលឿន និងមានស្ថេរភាព សូមបែងចែក SRT ជាផ្នែក ~20,000–50,000 តួអក្សរ ហើយផលិតម្ដងមួយៗ។

## ការដាក់ឲ្យដំណើរការលើ Render

គេហទំព័រនេះដំណើរការ **ទាំងអស់នៅលើ Render** — API `/api/process-multi` និង static frontend ដំណើរការពីរក្នុង FastAPI (Python) តែមួយ។ Cloudflare Worker ត្រូវបានលុបចេញ។

**វិធីទី១ — Blueprint (ស្វ័យប្រវត្តិ)**

1. Push repo នេះទៅ GitHub។
2. នៅ [Render Dashboard](https://dashboard.render.com) → **New** → **Blueprint** → ជ្រើស repo នេះ។ Render នឹងអាន `render.yaml` ដោយស្វ័យប្រវត្តិ។
3. ចុច **Apply**។ សេវាឈ្មោះ `tts-srt-kh` នឹង build ជាមួយ `pip install -r requirements.txt` ហើយដំណើរការដោយ `uvicorn app:app --host 0.0.0.0 --port $PORT`។

**វិធីទី២ — Web Service ដោយដៃ**

- Runtime: **Python**
- Build Command: `pip install -r requirements.txt`
- Start Command: `uvicorn app:app --host 0.0.0.0 --port $PORT`

**ដំណើរការនៅលើម៉ាស៊ីន (local)**

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python3 -m uvicorn app:app --reload --host 0.0.0.0 --port 7860   # ឬ npm run dev
npm test    # frontend tests (ត្រូវការ Node 22+)
pytest      # API tests
```

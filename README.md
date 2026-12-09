# Meridian Streets — M3.9 Road Alignment Candidate v0.1

**Candidate-only।** Master, G0, M1, M2, original road layout ও accepted trail পরিবর্তন করা হয়নি। কিছু merge করা হয়নি।

## ফলাফল
| Road | Candidate | অবস্থা |
|---|---|---|
| R14 | **R14-B (প্রস্তাবিত)** | Design gate পাস। Original থেকে সর্বোচ্চ 148 m সরে; R19 junction অক্ষত |
| R14 | R14-A / R14-C | A সবচেয়ে ছোট কিন্তু 543 m পর্যন্ত সরে; C original-এর সবচেয়ে কাছে |
| R08 | R08-FULL (lookout পর্যন্ত) | **FAIL** |
| R08 | **R08-VP-B (প্রস্তাবিত proposal)** / VP-A | (1280, -2286), প্রায় 248 m উচ্চতায় শেষ। **আপনার অনুমোদন লাগবে** |

**কোনো candidate সম্পূর্ণ PASS নয়।** Design profile 12%-এর নিচে, কিন্তু 10 m G0 heightfield-এ বসালে adjacent grade 12% ছাড়ায়। Game-এ grade ধরে রাখতে design height-সহ আলাদা road mesh ও collision লাগবে।

## আমার ধরা সীমা (অনুমান; অনুমোদিত standard নয়)
- Shoulder 1.5 m প্রতি পাশে; surface width R08 8 m, R14 7 m
- Batter: cut 1H:1V, fill 1.5H:1V
- Min turn radius: R08 25 m, R14 30 m
- Footprint থেকে পানি ও coast পর্যন্ত অন্তত 10 m
- Max cut/fill 20 m (M3.7 থেকে নেওয়া)
- Design grade 11.5%-এ রাখা হয়েছে (12% সীমার margin)

## Bridge ও retaining wall
কোনোটি design বা ব্যবহার করা হয়নি। R14-এ inland/কাছাকাছি route-ই যথেষ্ট হয়েছে।

## খোলা বিষয়
- R07 বাদ গেলে এবং R08 নিচে শেষ হলে দুটি road-ই dead end হবে।
- নতুন R08 viewpoint থেকে Summit Lookout-এ হাঁটার কোনো link design করা হয়নি।
- Route grid search থেকে এসেছে; কিছু বাঁক কৌণিক, হাতে spline refinement দরকার। বদলালে আবার validate করতে হবে।
- Vehicle, collision, browser, AI, drainage ও slope stability পরীক্ষা করা হয়নি।

## আগের milestone-এ যা ধরা পড়েছে
- M3.7: R06/R21 sidecar raster থেকে মাপলে adjacent grade প্রায় 21% (report-এ 12% লেখা ছিল)।
- M3.8: R14-এর তিনটি candidate-ই R19 junction থেকে 21–125 m সরে গিয়েছিল।

## আবার চালানো
একটি খালি folder-এ চারটি input ZIP `inputs/`-এ রাখুন, প্রতিটি `src/<zip-name>/`-এ extract করুন, `tools/` copy করুন। Python (numpy, scipy, matplotlib), Node ও g++ লাগবে।

    mkdir -p data out
    node tools/export_m1.mjs "<M3.5 project folder>" data/m1_world.json
    g++ -O2 -std=c++17 tools/search.cpp -o tools/search
    export PYTHONPATH=tools
    python3 tools/make_paths.py main
    python3 tools/make_paths.py stress
    python3 tools/build.py && python3 tools/report.py

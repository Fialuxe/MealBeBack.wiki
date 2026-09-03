詳細はconsolecheck.cs（on Assets/）を適当なGameObjectにアタッチして試してみてください


* Vive UltimateはHTCViveTracker<n> としてUnity上で認識されるようです
* ここの<n>は1から10までくらいの数字で、この数字はSteamVR上で設定するロールで、上から順に対応するようです
* たまに反応しなくなるロールがあるようです。その場合はその都度対応する方針を取ります

* また、com.unity.xr.openxr の HTC Vive Tracker Profile は、複数トラッカーで2個目の pose が更新されない／デバイスが1個に潰れる不具合の報告が過去にあったようです。ここの箇条書きは備忘録
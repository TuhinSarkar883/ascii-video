# ASCII Video
![demo](demo.gif)
## Code
```python
import cv2, sys, time, numpy as np

W, H, COLS, ROWS = 6, 8, 170, 70
T = np.zeros((10, H, W), np.uint8)
for i, ch in enumerate(" .:-=+cxo#"):
    cv2.putText(T[i], ch, (0, H-1), cv2.FONT_HERSHEY_PLAIN, 0.6, 255, 1)
T = T / 255
order = np.random.rand(ROWS, COLS)

def ascii_frame(f, reveal=1.0):
    s = cv2.resize(f, (COLS, ROWS), interpolation=cv2.INTER_AREA)
    idx = (cv2.cvtColor(s, cv2.COLOR_BGR2GRAY) / 256 * 6 + 4).astype(int)
    idx[order > reveal] = 0
    mask = T[idx].swapaxes(1, 2).reshape(ROWS*H, COLS*W)
    color = cv2.resize(s, (COLS*W, ROWS*H), interpolation=cv2.INTER_NEAREST)
    return np.clip(color * (0.45 + 1.4*mask[..., None]), 0, 255).astype(np.uint8) * (order <= reveal).repeat(H, 0).repeat(W, 1)[..., None]

cap = cv2.VideoCapture(sys.argv[1])
delay = 1 / (cap.get(cv2.CAP_PROP_FPS) or 30)
start = time.time()
while True:
    t = time.time()
    ok, f = cap.read()
    if not ok:
        cap.set(cv2.CAP_PROP_POS_FRAMES, 0)
        ok, f = cap.read()
        if not ok: break
    cv2.imshow("ASCII Eyes", ascii_frame(f, min(1, (t-start)/5)))
    if cv2.waitKey(max(1, int((delay-(time.time()-t))*1000))) == 27: break

```

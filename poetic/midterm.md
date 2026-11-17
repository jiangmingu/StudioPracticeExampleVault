`import cv2`

`import math`

`from pathlib import Path`

  

# `视频位置`

`folder = Path(__file__).resolve().parent`

  

`state = "still"`

`video = cv2.VideoCapture(str(folder / "still.mp4"))`

  

# `要吹出的词`

`sentence = "wind breeze air whisper"`

`words = sentence.split()`

`word_number = 0`

  

# `当前文字的位置和速度`

`x = 400`

`y = 250`

`angle = 0`

`fall_speed = 0`

  

`word_active = False`

`old_words = []`

`ground_y = 520`

  
  

# `点击按钮`

`def mouse_click(event, mouse_x, mouse_y, flags, param):`

`global state, video, word_active, fall_speed`

  

`if event == cv2.EVENT_LBUTTONDOWN:`

`if 30 <= mouse_x <= 150 and 480 <= mouse_y <= 530:`

  

`if state == "still":`

`state = "work"`

`word_active = True`

`fall_speed = 0`

  

`elif state == "work":`

`state = "end"`

`fall_speed = 0`

  

`else:`

`return`

  

# `切换视频，保留文字当前位置`

`video.release()`

`video = cv2.VideoCapture(`

`str(folder / (state + ".mp4"))`

`)`

  
  

`cv2.namedWindow("Poetic Machine")`

`cv2.setMouseCallback("Poetic Machine", mouse_click)`

  

`while True:`

`success, frame = video.read()`

  

# `视频播放结束`

`if not success:`

`if state == "end":`

`state = "still"`

`video.release()`

`video = cv2.VideoCapture(`

`str(folder / "still.mp4")`

`)`

`else:`

`video.set(cv2.CAP_PROP_POS_FRAMES, 0)`

  

`success, frame = video.read()`

  

`if not success:`

`print("无法读取视频，请检查文件名和位置")`

`break`

  

`frame = cv2.resize(frame, (1000, 562))`

  

# `按钮状态`

`if state == "work":`

`color = (0, 0, 255)`

`label = "ON"`

`else:`

`color = (150, 150, 150)`

`label = "OFF"`

  

# `当前文字的动画`

`if word_active:`

  

`if state == "work":`

# `风托着文字，沿波浪线向右移动`

`x = min(x + 2, 700)`

`angle = angle + 0.05`

  

# `逐渐靠近波浪线，避免重新开启时突然跳动`

`target_y = 250 + 15 * math.sin(angle)`

`y = y + (target_y - y) * 0.05`

  

`else:`

# `风停了，文字受重力下落`

`fall_speed = fall_speed + 0.08`

`y = y + fall_speed`

  

# `到达地面，保存这个词`

`if y >= ground_y:`

`old_words.append(`

`(words[word_number], int(x), ground_y)`

`)`

`ground_y = ground_y - 20`

  

`word_active = False`

  

# `准备下一个词`

`word_number = word_number + 1`

`if word_number >= len(words):`

`word_number = 0`

  

`x = 400`

`y = 250`

`angle = 0`

`fall_speed = 0`

  

`else:`

# `显示正在运动的词`

`cv2.putText(`

`frame,`

`words[word_number],`

`(int(x), int(y)),`

`cv2.FONT_HERSHEY_SIMPLEX,`

`1,`

`(0, 0, 0),`

`1,`

`cv2.LINE_AA`

`)`

  

# `显示所有已经落地的词`

`for text, old_x, old_y in old_words:`

`cv2.putText(`

`frame,`

`text,`

`(old_x, old_y),`

`cv2.FONT_HERSHEY_SIMPLEX,`

`1,`

`(0, 0, 0),`

`1,`

`cv2.LINE_AA`

`)`

  

# `画按钮`

`cv2.rectangle(`

`frame,`

`(30, 480),`

`(150, 530),`

`color,`

`-1`

`)`

  

`cv2.putText(`

`frame,`

`label,`

`(60, 515),`

`cv2.FONT_HERSHEY_SIMPLEX,`

`0.8,`

`(255, 255, 255),`

`2`

`)`

  

`cv2.imshow("Poetic Machine", frame)`

  

# `按 Q 或关闭窗口退出`

`key = cv2.waitKey(33) & 0xFF`

  

`if key == ord("q"):`

`break`

  

`if cv2.getWindowProperty(`

`"Poetic Machine", cv2.WND_PROP_VISIBLE`

`) < 1:`

`break`

  

`video.release()`

`cv2.destroyAllWindows()`
# Hi!

I study Applied Physics and Electrical Engineering at Linköping University, and I like building things that solve real problems, often with AI. Here are some of my projects.

## Projects

### [Theory Trainer](https://github.com/AxelFredriksson/theory-trainer)
A PWA for studying theory before exams, made for iPad with a pencil. Cards are scheduled with spaced repetition (FSRS), and answers, including handwritten ones, are graded by an AI in a Supabase edge function. The cards are generated from course material by a chain of agents that both creates and reviews them. I use the app in my own courses.

`React` `TypeScript` `Vite` `Supabase` `PostgreSQL` `Vitest` `Claude/Gemini API`

### [LLM Overlay](https://github.com/AxelFredriksson/AI-overlay)
A desktop tool for Windows. A keyboard shortcut puts a transparent frame over any part of the screen, and you can ask Google Gemini about what is inside it without switching windows. Sessions are saved in a history.

`Python` `Gemini API` `Windows`

### [Hand Painter](https://github.com/AxelFredriksson/hand-painter)
Draw in the air through your webcam. Both hands are tracked in real time with MediaPipe: one hand moves the brush, and a pinch with the other decides when to draw. The program is built from interchangeable modules for tracking, smoothing, gestures and drawing.

`Python` `MediaPipe` `OpenCV` `Pygame`

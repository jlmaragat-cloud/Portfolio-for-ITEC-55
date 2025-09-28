# TODO: Make content from other HTML files automatically appear in ALL (index.html)

- [x] Update index.html: Replace the generic <section class="card"> with subsections for each category (Seatwork, Quizzes, Lab Activities, Exam), each with an <h3> title and a <div> for content insertion.
- [x] Add JavaScript to index.html: Include a <script> that fetches HTML from seatwork.html, quizzes.html, lab.html, and exam.html, extracts the <main> content, and appends it to the corresponding <div> in index.html.
- [x] Ensure JavaScript handles errors (e.g., fetch failures) and runs on DOMContentLoaded.
- [ ] Suggest running a local server (e.g., VS Code Live Server) to enable fetch() for local files and test the automatic inclusion.

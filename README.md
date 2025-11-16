    <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Notes App (Bootstrap Cards)</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">

  <style>
    body { background: #f5f5f5; }
    .note-card textarea { height: 120px; resize: none; }
  </style>
</head>
<body>
  <div class="container py-4">
    <h2 class="text-center mb-4">Simple Notes App</h2>

    <div class="mb-3 d-flex gap-2">
      <input id="noteTitle" type="text" class="form-control" placeholder="Enter note title">
      <button class="btn btn-primary" onclick="addNote()">Add Note</button>
    </div>

    <div id="notesContainer" class="row gy-3"></div>
  </div>

  <script>
  let notes = JSON.parse(localStorage.getItem('notes')) || [];

  function save() {
    localStorage.setItem('notes', JSON.stringify(notes));
  }

  function render() {
    const area = document.getElementById('notesContainer');
    area.innerHTML = '';

    notes.forEach((note, i) => {
      const card = document.createElement('div');
      card.className = 'card p-3 mb-2';

      const title = document.createElement('h5');
      title.textContent = note.title;
      title.onclick = () => toggle(i);

      const box = document.createElement('div');
      box.style.display = 'none';
      box.innerHTML = `
        <textarea class='form-control mb-2' oninput="edit(${i}, this.value)">${note.content}</textarea>
        <button class='btn btn-success btn-sm me-1' onclick='saveNote(${i})'>Save</button>
        <button class='btn btn-warning btn-sm me-1' onclick='rename(${i})'>Rename</button>
        <button class='btn btn-danger btn-sm' onclick='removeNote(${i})'>Delete</button>
      `;

      card.appendChild(title);
      card.appendChild(box);
      area.appendChild(card);
    });
  }

  function addNote() {
    const title = document.getElementById('noteTitle').value.trim();
    if (!title) return;

    notes.push({ title: cap(title), content: '' });
    save();
    render();
    document.getElementById('noteTitle').value = '';
  }

  function toggle(i) {
    const card = document.querySelectorAll('.card div')[i];
    card.style.display = card.style.display === 'block' ? 'none' : 'block';
  }

  function edit(i, val) {
    notes[i].content = cap(val);
    save();
  }

  function saveNote(i) {
    save();

    // Close ONLY this note box
    const card = document.querySelectorAll('.card div')[i];
    card.style.display = 'none';
  }

  function rename(i) {
    const noteTitle = prompt('Enter new title:', notes[i].title);
    if (noteTitle) notes[i].title = cap(noteTitle);
    save();
    render();
  }

  function removeNote(i) {
    notes.splice(i, 1);
    save();
    render();
  }

  function cap(str) {
    return str.charAt(0).toUpperCase() + str.slice(1);
  }

  render();
</script>
</body>
</html>

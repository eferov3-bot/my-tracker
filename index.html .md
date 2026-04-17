<!DOCTYPE html>  
<html>  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">  
    <title>Мой трекер</title>  
    <style>  
        body { background: #0a0a0a; color: #eee; font-family: system-ui; padding: 20px; margin: 0; }  
        .task { background: #1e1e1e; margin: 10px 0; padding: 15px; border-radius: 12px; display: flex; align-items: center; gap: 12px; }  
        .task-text { flex: 1; font-size: 18px; }  
        .checkbox { width: 28px; height: 28px; border-radius: 8px; border: 2px solid #555; background: #000; cursor: pointer; }  
        .checked { background: #4caf50; border-color: #4caf50; }  
        button { background: #333; color: white; border: none; padding: 12px 20px; border-radius: 30px; font-size: 16px; margin-top: 20px; width: 100%; }  
        input { width: calc(100% - 24px); padding: 12px; background: #1e1e1e; border: none; border-radius: 30px; color: white; font-size: 16px; margin-top: 10px; }  
        h1 { font-size: 28px; margin-bottom: 20px; text-align: center; }  
    </style>  
</head>  
<body>  
    <h1>📋 ПРОДУКТИВНОСТЬ</h1>  
    <div id="tasksList"></div>  
    <input type="text" id="newTask" placeholder="Новая задача...">  
    <button onclick="addTask()">➕ Добавить</button>  
  
    <script>  
        let tasks = JSON.parse(localStorage.getItem('tasks')) || [];  
  
        function save() {  
            localStorage.setItem('tasks', JSON.stringify(tasks));  
            render();  
        }  
  
        function render() {  
            const container = document.getElementById('tasksList');  
            container.innerHTML = '';  
            tasks.forEach((task, index) => {  
                const div = document.createElement('div');  
                div.className = 'task';  
                div.innerHTML = `  
                    <div class="checkbox ${task.done ? 'checked' : ''}" onclick="toggle(${index})"></div>  
                    <div class="task-text" style="${task.done ? 'text-decoration: line-through; opacity: 0.6;' : ''}">${escapeHtml(task.text)}</div>  
                    <span style="color:#ff5555; font-size:24px; cursor:pointer;" onclick="deleteTask(${index})">🗑️</span>  
                `;  
                container.appendChild(div);  
            });  
        }  
  
        function toggle(i) { tasks[i].done = !tasks[i].done; save(); }  
        function deleteTask(i) { tasks.splice(i,1); save(); }  
        function addTask() {  
            let input = document.getElementById('newTask');  
            let text = input.value.trim();  
            if(text) { tasks.push({text: text, done: false}); input.value = ''; save(); }  
        }  
        function escapeHtml(str) { return str.replace(/[&<>]/g, function(m){if(m==='&') return '&amp;'; if(m==='<') return '&lt;'; if(m==='>') return '&gt;'; return m;}); }  
        render();  
    </script>  
</body>  
</html>  

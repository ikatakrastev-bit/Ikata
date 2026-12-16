# Ikata [ustroystva1.html](https://github.com/user-attachments/files/36430315/ustroystva1.html)
<!doctype html>
<html lang="bg">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Регистър на устройства</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: auto; max-width: 1000px; padding: 20px; font: 16px/1.5 system-ui, sans-serif; color: #172638; background: #f4f7fa; }
    section { margin: 16px 0; padding: 20px; background: white; border-radius: 12px; }
    h2 { margin-top: 0; }
    .fields { display: grid; grid-template-columns: repeat(auto-fit, minmax(185px, 1fr)); gap: 12px; }
    label { display: grid; gap: 4px; font-weight: 600; }
    input, select, button { padding: 8px; font: inherit; border: 1px solid #8998a8; border-radius: 5px; }
    button { background: white; cursor: pointer; margin: 3px; }
    button[type="submit"] { color: white; background: #164e82; }
    .actions { margin-top: 12px; }
    .scroll { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; }
    th, td { text-align: left; padding: 8px; border-bottom: 1px solid #d8e0e8; }
    th { background: #eef3f8; }
    #message { font-weight: 600; }
  </style>
</head>
<body>
  <h1>Регистър на устройства</h1>
  <p id="message" role="status"></p>

  <section>
    <h2 id="formTitle">Ново устройство</h2>
    <form id="deviceForm">
      <div class="fields">
        <label>Име <input id="deviceName" required maxlength="100" placeholder="Офис принтер"></label>
        <label>IPv4 адрес <input id="ip" required maxlength="15" placeholder="192.168.1.10"></label>
        <label>Тип <input id="kind" required maxlength="60" placeholder="Принтер"></label>
        <label>Статус
          <select id="state">
            <option>Активно</option>
            <option>Неактивно</option>
            <option>В ремонт</option>
          </select>
        </label>
      </div>
      <div class="actions">
        <button id="save" type="submit">Добави устройство</button>
        <button id="cancel" type="button" hidden>Отказ</button>
      </div>
    </form>
  </section>

  <section>
    <h2>Всички устройства (<span id="count">0</span>)</h2>
    <div class="scroll">
      <table>
        <thead><tr><th>Име</th><th>IP адрес</th><th>Тип</th><th>Статус</th><th>Действия</th></tr></thead>
        <tbody id="rows"></tbody>
      </table>
    </div>
  </section>

  <script>
    "use strict";
    const $ = id => document.getElementById(id);
    const key = "bg.device-register.v1";
    let devices = [], editing = null;
    const say = text => { $("message").textContent = text; };

    function persist(next) {
      try {
        localStorage.setItem(key, JSON.stringify(next));
        devices = next;
        render();
        return true;
      } catch {
        say("Промяната не е запазена. Провери дали браузърът позволява локално съхранение и има свободно място.");
        return false;
      }
    }

    function resetForm() {
      editing = null;
      $("deviceForm").reset();
      $("formTitle").textContent = "Ново устройство";
      $("save").textContent = "Добави устройство";
      $("cancel").hidden = true;
    }

    function edit(index) {
      const d = devices[index];
      editing = index;
      $("deviceName").value = d.name;
      $("ip").value = d.ip;
      $("kind").value = d.kind;
      $("state").value = d.state;
      $("formTitle").textContent = "Редактиране на устройство";
      $("save").textContent = "Запази промените";
      $("cancel").hidden = false;
      say("");
      $("deviceName").focus();
    }

    function remove(index) {
      if (!confirm(`Да се изтрие ли „${devices[index].name}“?`)) return;
      if (!persist(devices.filter((_, i) => i !== index))) return;
      if (editing === index) resetForm();
      else if (editing !== null && editing > index) editing--;
      say("Устройството е изтрито.");
    }

    function render() {
      const body = $("rows");
      body.replaceChildren();
      $("count").textContent = devices.length;
      if (!devices.length) {
        const cell = body.insertRow().insertCell();
        cell.colSpan = 5;
        cell.textContent = "Няма добавени устройства.";
      }
      devices.forEach((d, i) => {
        const row = body.insertRow();
        for (const value of [d.name, d.ip, d.kind, d.state]) {
          row.insertCell().textContent = value;
        }
        const actions = row.insertCell();
        for (const [label, fn] of [["Редактирай", edit], ["Изтрий", remove]]) {
          const button = document.createElement("button");
          button.type = "button";
          button.textContent = label;
          button.setAttribute("aria-label", `${label}: ${d.name}`);
          button.onclick = () => fn(i);
          actions.append(button);
        }
      });
    }

    $("cancel").onclick = () => { resetForm(); say("Редактирането е отменено."); };
    $("deviceForm").onsubmit = event => {
      event.preventDefault();
      const d = {
        name: $("deviceName").value.trim(),
        ip: $("ip").value.trim(),
        kind: $("kind").value.trim(),
        state: $("state").value
      };
      if (!d.name || !d.kind) {
        say("Името и типът не могат да съдържат само интервали.");
        $(d.name ? "kind" : "deviceName").focus();
        return;
      }
      const parts = d.ip.split(".");
      if (parts.length !== 4 || !parts.every(p => /^(0|[1-9]\d{0,2})$/.test(p) && Number(p) <= 255)) {
        say("Въведи валиден IPv4 адрес, например 192.168.1.10.");
        $("ip").focus();
        return;
      }
      const next = devices.slice();
      const isNew = editing === null;
      if (isNew) next.push(d);
      else next[editing] = d;
      if (persist(next)) {
        resetForm();
        say(isNew ? "Устройството е добавено." : "Промените са запазени.");
      }
    };

    try {
      const raw = localStorage.getItem(key);
      const saved = raw === null ? [] : JSON.parse(raw);
      if (!Array.isArray(saved) || !saved.every(d => d &&
          ["name", "ip", "kind", "state"].every(k => typeof d[k] === "string"))) {
        throw new Error("Невалидни записи");
      }
      devices = saved;
      render();
    } catch {
      $("save").disabled = true;
      say("Записите не могат да бъдат прочетени. Добавянето е блокирано, за да не се презапишат съществуващи данни.");
    }
  </script>
</body>
</html>

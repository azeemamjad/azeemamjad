# Hey, I'm Azeem Amjad 👋

**Backend Developer · Automation Specialist · Systems Builder**

I build the infrastructure that powers real businesses — from trading platforms to restaurant management systems. I care about clean architecture, reliable automation, and software that actually ships.

---

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Azeem Amjad – Skills</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #f4f3ef;
    --bg-card: #ffffff;
    --border: #e0ddd6;
    --border-hover: #ccc9c0;
    --text-primary: #1a1a18;
    --text-secondary: #6b6860;
    --text-muted: #a09d96;
    --legend-hover: #f0ede8;
    --tooltip-bg: #ffffff;
    --chart-border: #f4f3ef;
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #0d0f12;
      --bg-card: #13161b;
      --border: #2a2d34;
      --border-hover: #3a3d46;
      --text-primary: #e8e6e0;
      --text-secondary: #6b6f78;
      --text-muted: #4e5260;
      --legend-hover: #1c1f26;
      --tooltip-bg: #1c1f26;
      --chart-border: #0d0f12;
    }
  }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text-primary);
    min-height: 100vh;
    padding: 48px 24px;
    transition: background 0.2s, color 0.2s;
  }

  h1 {
    font-size: 13px;
    font-weight: 500;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text-secondary);
    text-align: center;
    margin-bottom: 40px;
    font-family: 'DM Mono', monospace;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 24px;
    max-width: 780px;
    margin: 0 auto;
  }

  .card {
    background: var(--bg-card);
    border: 0.5px solid var(--border);
    border-radius: 16px;
    padding: 28px 24px 24px;
    transition: background 0.2s, border-color 0.2s;
  }

  .card-title {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--text-muted);
    font-family: 'DM Mono', monospace;
    margin-bottom: 20px;
  }

  .chart-wrap {
    position: relative;
    width: 180px;
    height: 180px;
    margin: 0 auto 20px;
  }

  canvas { display: block; }

  .center-label {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
    pointer-events: none;
  }

  .center-label .val {
    font-size: 22px;
    font-weight: 600;
    color: var(--text-primary);
    line-height: 1;
  }

  .center-label .sub {
    font-size: 10px;
    color: var(--text-muted);
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.06em;
    margin-top: 3px;
  }

  .legend {
    display: flex;
    flex-direction: column;
    gap: 9px;
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    padding: 6px 8px;
    border-radius: 8px;
    transition: background 0.15s;
  }

  .legend-item:hover { background: var(--legend-hover); }

  .legend-item.dimmed { opacity: 0.35; }

  .dot {
    width: 10px; height: 10px;
    border-radius: 3px;
    flex-shrink: 0;
  }

  .legend-name {
    font-size: 13px;
    color: var(--text-secondary);
    flex: 1;
  }

  .legend-pct {
    font-size: 12px;
    font-family: 'DM Mono', monospace;
    color: var(--text-muted);
  }

  .tooltip {
    position: fixed;
    background: var(--tooltip-bg);
    border: 0.5px solid var(--border);
    border-radius: 8px;
    padding: 8px 12px;
    font-size: 13px;
    color: var(--text-primary);
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.15s;
    z-index: 100;
    white-space: nowrap;
  }

  .tooltip.visible { opacity: 1; }
</style>
</head>
<body>

<h1>Azeem Amjad &nbsp;/&nbsp; skills</h1>

<div class="grid">
  <div class="card">
    <p class="card-title">Tech stack</p>
    <div class="chart-wrap">
      <canvas id="stackChart" width="180" height="180"></canvas>
      <div class="center-label">
        <div class="val" id="stackVal">5</div>
        <div class="sub">languages</div>
      </div>
    </div>
    <div class="legend" id="stackLegend"></div>
  </div>

  <div class="card">
    <p class="card-title">Work areas</p>
    <div class="chart-wrap">
      <canvas id="areasChart" width="180" height="180"></canvas>
      <div class="center-label">
        <div class="val" id="areasVal">4</div>
        <div class="sub">domains</div>
      </div>
    </div>
    <div class="legend" id="areasLegend"></div>
  </div>
</div>

<div class="tooltip" id="tooltip"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
const tooltip = document.getElementById('tooltip');

const stackData = {
  labels: ['Python', 'Node.js / JS', 'C#', 'C++', 'Java'],
  values: [25, 25, 20, 15, 15],
  colors: ['#7F77DD', '#1D9E75', '#D85A30', '#378ADD', '#888780']
};

const areasData = {
  labels: ['Backend APIs', 'Automation', 'DevOps', 'Database Design'],
  values: [30, 30, 20, 20],
  colors: ['#7F77DD', '#1D9E75', '#D85A30', '#378ADD']
};

function getBorderColor() {
  return matchMedia('(prefers-color-scheme: dark)').matches ? '#0d0f12' : '#f4f3ef';
}

function buildChart(canvasId, legendId, centerValId, centerSub, data) {
  const ctx = document.getElementById(canvasId).getContext('2d');

  const chart = new Chart(ctx, {
    type: 'doughnut',
    data: {
      labels: data.labels,
      datasets: [{
        data: data.values,
        backgroundColor: data.colors,
        borderColor: getBorderColor(),
        borderWidth: 3,
        hoverBorderWidth: 3,
        hoverOffset: 6
      }]
    },
    options: {
      responsive: false,
      cutout: '68%',
      plugins: {
        legend: { display: false },
        tooltip: { enabled: false }
      },
      onHover: (event, elements) => {
        const centerVal = document.getElementById(centerValId);
        if (elements.length > 0) {
          const i = elements[0].index;
          centerVal.textContent = data.values[i] + '%';
          tooltip.textContent = data.labels[i] + ' — ' + data.values[i] + '%';
          tooltip.classList.add('visible');
        } else {
          centerVal.textContent = centerSub === 'languages' ? '5' : '4';
          tooltip.classList.remove('visible');
        }
      }
    }
  });

  document.getElementById(canvasId).addEventListener('mousemove', e => {
    tooltip.style.left = (e.clientX + 14) + 'px';
    tooltip.style.top = (e.clientY - 10) + 'px';
  });

  const legendEl = document.getElementById(legendId);
  data.labels.forEach((label, i) => {
    const item = document.createElement('div');
    item.className = 'legend-item';
    item.innerHTML = `
      <span class="dot" style="background:${data.colors[i]}"></span>
      <span class="legend-name">${label}</span>
      <span class="legend-pct">${data.values[i]}%</span>
    `;

    item.addEventListener('mouseenter', () => {
      chart.setDatasetVisibility(0, true);
      const meta = chart.getDatasetMeta(0);
      meta.data.forEach((arc, idx) => {
        arc.options.backgroundColor = idx === i
          ? data.colors[idx]
          : data.colors[idx] + '33';
      });
      chart.update('none');
      document.getElementById(centerValId).textContent = data.values[i] + '%';
      legendEl.querySelectorAll('.legend-item').forEach((el, idx) => {
        el.classList.toggle('dimmed', idx !== i);
      });
    });

    item.addEventListener('mouseleave', () => {
      const meta = chart.getDatasetMeta(0);
      meta.data.forEach((arc, idx) => {
        arc.options.backgroundColor = data.colors[idx];
      });
      chart.update('none');
      document.getElementById(centerValId).textContent = centerSub === 'languages' ? '5' : '4';
      legendEl.querySelectorAll('.legend-item').forEach(el => el.classList.remove('dimmed'));
    });

    legendEl.appendChild(item);
  });

  return chart;
}

buildChart('stackChart', 'stackLegend', 'stackVal', 'languages', stackData);
buildChart('areasChart', 'areasLegend', 'areasVal', 'domains', areasData);
</script>
</body>
</html>

## 🚀 Live Projects

### [Orewire.com](https://orewire.com)
> Platform for traders and mining experts

A specialized platform serving the trading and mining industry. Built for performance, reliability, and the specific workflows of professionals in these fields.

### [Rafikis.ae](https://rafikis.ae)
> Restaurant management & web presence

Designed and developed the full web solution for Rafikis, a UAE-based restaurant, covering everything from the customer-facing site to backend systems.

---

## 🛠️ Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

**Expertise**

| Area | Focus |
|------|-------|
| Backend APIs | REST API design, server-side architecture, scalable systems |
| Automation | Workflow automation, scripting, process optimization |
| DevOps / Deployment | CI/CD, containerization, cloud infrastructure |
| Database Design | Schema design, query optimization, data pipelines |

**Experience:** 3-5 years

---

## 💬 Let's Connect

- 🌐 Working on: [Orewire.com](https://orewire.com)
- 📍 Based in Pakistan

---

*Open to collaborations, freelance projects, and interesting problems worth solving.*

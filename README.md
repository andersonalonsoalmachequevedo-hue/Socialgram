<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Socialgram · Crear Cuenta</title>
  <style>
    :root {
      --bg: #fafafa;
      --card: #ffffff;
      --border: #dbdbdb;
      --text: #262626;
      --muted: #737373;
      --primary: #0095f6;
      --primary-hover: #1877f2;
      --danger: #ed4956;
      --success: #00a884;
      --gradient: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px 16px 60px;
    }

    .top-bar {
      width: 100%;
      max-width: 440px;
      display: flex;
      justify-content: flex-end;
      margin-bottom: 12px;
    }

    .btn-admin {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--muted);
      font-size: 12px;
      padding: 6px 12px;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-admin:hover {
      background: #efefef;
      color: var(--text);
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      width: 100%;
      max-width: 440px;
      padding: 32px 28px;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
    }

    .brand {
      text-align: center;
      margin-bottom: 20px;
    }

    .brand-logo {
      display: inline-block;
      font-size: 32px;
      font-weight: 800;
      letter-spacing: -1px;
      background: var(--gradient);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 6px;
    }

    .brand p {
      color: var(--muted);
      font-size: 14px;
      font-weight: 500;
      line-height: 1.4;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 4px;
      font-weight: 600;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 10px 12px;
      background: #fafafa;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 14px;
      color: var(--text);
      outline: none;
    }

    .form-group input:focus,
    .form-group textarea:focus {
      border-color: #a8a8a8;
      background: #fff;
    }

    .btn {
      width: 100%;
      padding: 10px 16px;
      border: none;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s, opacity 0.2s;
      margin-top: 8px;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-outline {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text);
    }

    .btn-outline:hover {
      background: #f5f5f5;
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .note {
      font-size: 12px;
      color: var(--muted);
      text-align: center;
      margin-top: 14px;
      line-height: 1.4;
    }

    .terms-box {
      border: 1px solid var(--border);
      border-radius: 6px;
      background: #fafafa;
      height: 260px;
      overflow-y: auto;
      padding: 14px;
      font-size: 12.5px;
      line-height: 1.55;
      color: #444;
      margin: 14px 0;
    }

    .terms-box h3 {
      font-size: 14px;
      color: var(--text);
      margin-bottom: 10px;
      text-align: center;
    }

    .clause {
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid #ececec;
    }

    .clause strong {
      color: var(--text);
    }

    .checkbox-row {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      font-size: 13px;
      color: var(--text);
      margin: 12px 0;
      line-height: 1.4;
    }

    .checkbox-row input {
      margin-top: 3px;
      cursor: pointer;
    }

    .hidden {
      display: none !important;
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      margin-bottom: 12px;
    }

    .badge-danger {
      background: #fde8e8;
      color: #b91c1c;
    }

    .badge-success {
      background: #e6f7f2;
      color: #047857;
    }

    .debrief-box {
      background: #f4f6f8;
      border-left: 4px solid var(--primary);
      padding: 12px 14px;
      border-radius: 4px;
      font-size: 13px;
      line-height: 1.5;
      margin: 14px 0;
    }

    .clause-highlight {
      background: #fff3cd;
      border: 1px solid #ffeeba;
      color: #856404;
      padding: 10px 12px;
      border-radius: 6px;
      font-size: 12.5px;
      margin: 12px 0;
      line-height: 1.45;
    }

    /* Admin Modal / Panel */
    .admin-panel {
      max-width: 780px;
      width: 100%;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 12px;
      margin: 16px 0;
    }

    .stat-card {
      background: #f8f9fa;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 14px;
      text-align: center;
    }

    .stat-card .num {
      font-size: 24px;
      font-weight: 700;
      color: var(--text);
    }

    .stat-card .lbl {
      font-size: 12px;
      color: var(--muted);
      margin-top: 4px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      margin-top: 14px;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 8px;
      text-align: left;
    }

    th {
      background: #f1f3f5;
      font-weight: 600;
    }

    .table-wrap {
      overflow-x: auto;
    }

    .admin-actions {
      display: flex;
      gap: 10px;

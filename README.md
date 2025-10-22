# ⚙️ MÓDULO 6 — CONFIGURAÇÕES DO SISTEMA

📂 Estrutura de pastas no backend:

backend/
├── models/
│   └── configuracoesModel.js
├── controllers/
│   └── configuracoesController.js
├── routes/
│   └── configuracoesRoutes.js
└── server.js

🔹 1. Banco de Dados (MySQL)

Adicione essas tabelas ao banco erp_db:

-- Tabela de Usuários
CREATE TABLE IF NOT EXISTS usuarios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  senha VARCHAR(255) NOT NULL,
  role ENUM('admin', 'usuario') DEFAULT 'usuario',
  ativo BOOLEAN DEFAULT TRUE
);

-- Tabela de Logs (registro de ações)
CREATE TABLE IF NOT EXISTS logs_sistema (
  id INT AUTO_INCREMENT PRIMARY KEY,
  usuario_id INT,
  acao VARCHAR(200),
  data_registro DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

-- Tabela de Parâmetros do Sistema
CREATE TABLE IF NOT EXISTS parametros_sistema (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100),
  valor VARCHAR(255)
);

🔹 2. models/configuracoesModel.js
import db from "../config/db.js";
import bcrypt from "bcrypt";

// Usuários
export const getUsuarios = async () => {
  const [rows] = await db.query("SELECT id, nome, email, role, ativo FROM usuarios");
  return rows;
};

export const addUsuario = async ({ nome, email, senha, role }) => {
  const senhaHash = await bcrypt.hash(senha, 10);
  await db.query(
    "INSERT INTO usuarios (nome, email, senha, role) VALUES (?, ?, ?, ?)",
    [nome, email, senhaHash, role]
  );
};

// Parâmetros
export const getParametros = async () => {
  const [rows] = await db.query("SELECT * FROM parametros_sistema");
  return rows;
};

export const setParametro = async (nome, valor) => {
  await db.query("INSERT INTO parametros_sistema (nome, valor) VALUES (?, ?)", [nome, valor]);
};

// Logs
export const addLog = async (usuario_id, acao) => {
  await db.query("INSERT INTO logs_sistema (usuario_id, acao) VALUES (?, ?)", [usuario_id, acao]);
};

export const getLogs = async () => {
  const [rows] = await db.query(`
    SELECT l.id, u.nome AS usuario, l.acao, l.data_registro
    FROM logs_sistema l
    LEFT JOIN usuarios u ON l.usuario_id = u.id
    ORDER BY l.data_registro DESC
  `);
  return rows;
};

🔹 3. controllers/configuracoesController.js
import * as Config from "../models/configuracoesModel.js";

export const listarUsuarios = async (req, res) => {
  try {
    const usuarios = await Config.getUsuarios();
    res.json(usuarios);
  } catch (err) {
    res.status(500).json({ message: "Erro ao listar usuários", err });
  }
};

export const criarUsuario = async (req, res) => {
  try {
    await Config.addUsuario(req.body);
    res.status(201).json({ message: "Usuário criado com sucesso" });
  } catch (err) {
    res.status(500).json({ message: "Erro ao criar usuário", err });
  }
};

export const listarParametros = async (req, res) => {
  try {
    const data = await Config.getParametros();
    res.json(data);
  } catch (err) {
    res.status(500).json({ message: "Erro ao buscar parâmetros", err });
  }
};

export const listarLogs = async (req, res) => {
  try {
    const data = await Config.getLogs();
    res.json(data);
  } catch (err) {
    res.status(500).json({ message: "Erro ao buscar logs", err });
  }
};

🔹 4. routes/configuracoesRoutes.js
import express from "express";
import { listarUsuarios, criarUsuario, listarParametros, listarLogs } from "../controllers/configuracoesController.js";

const router = express.Router();

router.get("/usuarios", listarUsuarios);
router.post("/usuarios", criarUsuario);
router.get("/parametros", listarParametros);
router.get("/logs", listarLogs);

export default router;

🔹 5. server.js

Adicione:

import configuracoesRoutes from "./routes/configuracoesRoutes.js";
app.use("/api/configuracoes", configuracoesRoutes);

🔹 6. Frontend — ConfiguracoesDashboard.jsx
import React, { useEffect, useState } from "react";
import axios from "axios";

export default function ConfiguracoesDashboard() {
  const [usuarios, setUsuarios] = useState([]);
  const [parametros, setParametros] = useState([]);
  const [logs, setLogs] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:5000/api/configuracoes/usuarios")
      .then(res => setUsuarios(res.data));

    axios.get("http://localhost:5000/api/configuracoes/parametros")
      .then(res => setParametros(res.data));

    axios.get("http://localhost:5000/api/configuracoes/logs")
      .then(res => setLogs(res.data));
  }, []);

  return (
    <section>
      <h2>⚙️ Configurações do Sistema</h2>

      <h3>Usuários</h3>
      <table border="1" cellPadding="5" width="100%">
        <thead>
          <tr>
            <th>Nome</th>
            <th>Email</th>
            <th>Função</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody>
          {usuarios.map(u => (
            <tr key={u.id}>
              <td>{u.nome}</td>
              <td>{u.email}</td>
              <td>{u.role}</td>
              <td>{u.ativo ? "Ativo" : "Inativo"}</td>
            </tr>
          ))}
        </tbody>
      </table>

      <h3 style={{ marginTop: 20 }}>Parâmetros do Sistema</h3>
      <ul>
        {parametros.map(p => (
          <li key={p.id}>
            <strong>{p.nome}:</strong> {p.valor}
          </li>
        ))}
      </ul>

      <h3 style={{ marginTop: 20 }}>Logs de Atividade</h3>
      <table border="1" cellPadding="5" width="100%">
        <thead>
          <tr>
            <th>Usuário</th>
            <th>Ação</th>
            <th>Data</th>
          </tr>
        </thead>
        <tbody>
          {logs.map(l => (
            <tr key={l.id}>
              <td>{l.usuario}</td>
              <td>{l.acao}</td>
              <td>{new Date(l.data_registro).toLocaleString()}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}

🔹 7. Integração no menu principal

Adicione no seu Sidebar ou NavBar:

<li><a href="/configuracoes">Configurações</a></li>


E no App.jsx:

import ConfiguracoesDashboard from "./pages/ConfiguracoesDashboard";
<Route path="/configuracoes" element={<ConfiguracoesDashboard />} />


✅ Resultado Final

Controle total de usuários, parâmetros do sistema e logs de ações.

Backend seguro com criptografia de senha (bcrypt).

Integração direta com o banco MySQL.

Layout no mesmo padrão dos outros módulos.

# app-banreservas-
tu banco de confianza 
>> }http://localhost:3000const res = await axios.post("https://tu-backend.railway.app/api/auth/login", {...});
>>   );
>>     </div>
>>       <div>{mensaje}</div>
>>       <h2>Dashboard Bancario</h2>
>>     <div>
>>   return (
>>
>>   }, [token]);
>>     fetchProtegida();
>>     };
>>       }
>>         setMensaje("No autorizado");
>>       } catch (err) {
>>         setMensaje(res.data.mensaje);
>>         });
>>           headers: { Authorization: `Bearer ${token}` }
>>         const res = await axios.get("http://localhost:4000/api/protegida", {
>>       try {
>>     const fetchProtegida = async () => {
>>   useEffect(() => {
>>
>>   const token = localStorage.getItem("token");
>>   const [mensaje, setMensaje] = useState("");
>> export default function Dashboard() {
>>
>> import axios from "axios";
>>               console.log ( ' cuenta creada ' ) } ) builder.build ( ) } } ) ( ) ; </script>import { useEffect, useState } from "react";
>> npx create-react-app banreservas-frontend
>> export default App;npm install react-router-domnpm startimportar  {  BlipChat  }  de  "blip-chat-widget" ;
>> nuevo  BlipChat ( )
>>   . withAppKey ( "TU-CLAVE-DE-APLICACIÓN" )
>>   . withButton ( {  color : "#2CC3D5"  } )
>>   . build ( ) ;
>>
>> }
>>   );
>>     </Router>
>>       </Routes>
>>         <Route path="/register" element={<Register />} />
>>         <Route path="/login" element={<Login />} />
>>       <Routes>
>>       </nav>
>>         <Link to="/register">Registro</Link>
>>         <Link to="/login">Login</Link>
>>       <nav>
>>     <Router>
>>   return (
>> function App() {
>>
>> import Register from "./pages/Register";
>> import Login from "./pages/Login";
>> }{ BrowserRouter as Router, Route, Routes, Link } from "react-router-dom";
>>   );
>>     </form>
>>       {success && <div style={{color: "green"}}>¡Registro exitoso!</div>}
>>       {error && <div style={{color: "red"}}>{error}</div>}
>>       <button type="submit">Registrarse</button>
>>       <input type="password" value={password} onChange={e => setPassword(e.target.value)} placeholder="Contraseña" />
>>       <input value={username} onChange={e => setUsername(e.target.value)} placeholder="Usuario" />
>>       <h2>Registro</h2>
>>     <form onSubmit={handleRegister}>
>>   return (
>>
>>   };
>>     }
>>       setSuccess(false);
>>       setError("No se pudo registrar el usuario");
>>     } catch (err) {
>>       setError("");
>>       setSuccess(true);
>>       await axios.post("http://localhost:4000/api/auth/register", { username, password });
>>     try {
>>     e.preventDefault();
>>   const handleRegister = async (e) => {
>>
>>   const [success, setSuccess] = useState(false);
>>   const [error, setError] = useState("");
>>   const [password, setPassword] = useState("");
>>   const [username, setUsername] = useState("");
>> export default function Register() {
>>
>> import axios from "axios";
>> }import { useState } from "react";
>>   );
>>     </form>
>>       {success && <div style={{color: "green"}}>¡Ingreso exitoso!</div>}
>>       {error && <div style={{color: "red"}}>{error}</div>}
>>       <button type="submit">Ingresar</button>
>>       <input type="password" value={password} onChange={e => setPassword(e.target.value)} placeholder="Contraseña" />
>>       <input value={username} onChange={e => setUsername(e.target.value)} placeholder="Usuario" />
>>       <h2>Iniciar sesión</h2>
>>     <form onSubmit={handleLogin}>
>>   return (
>>
>>   };
>>     }
>>       setSuccess(false);
>>       setError("Usuario o contraseña inválidos");
>>     } catch (err) {
>>       // Redirige al dashboard o página protegida si lo deseas
>>       setError("");
>>       setSuccess(true);
>>       localStorage.setItem("token", res.data.token);
>>       const res = await axios.post("http://localhost:4000/api/auth/login", { username, password });
>>     try {
>>     e.preventDefault();
>>   const handleLogin = async (e) => {
>>
>>   const [success, setSuccess] = useState(false);
>>   const [error, setError] = useState("");
>>   const [password, setPassword] = useState("");
>>   const [username, setUsername] = useState("");
>> export default function Login() {
>>
>> import axios from "axios";
>> cd banreservas-frontendnpm install axiosimport { useState } from "react";
>> >>     "exp": 1234567890
>> >>   }
>> >>   "password": "tucontraseña":http://localhost:4000/api/protegidaAuthorization: Bearer TU_TOKEN_AQUIMONGO_URI=mongodb://localhost:27017/banreservas-app
>> >> const PORT = process.env.P
>>   "password": "tucontraseña" "username": "tuusuario",
>>   "password": "tucontraseña"
>>   "username": "tuusuario",
>> JWT_SECRET=un_secreto_super_seguronode index.js"username": "usuario1",
>>   "password": "contraseñaSegura123"success": true{
>>   "username": "usuario1",
>>   "password": "contraseñaSegura123"
>> }{
>>   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
>> }{
>>   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
>> }{
>>   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
>> }{
>>   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
>> {
>>   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
>> }http://localhost:4000/api/protegidaBearer TU_TOKEN_AQUI(pon aquí el token que recibes en el login){
>>   "mensaje": "Acceso permitido solo con token válido",
>>   "user": {
>>     "userId": "el_id_del_usuario",
>>     "iat": 1234567890,
>>     "exp": 1234567890
>>   }
>>   "password": "tucontraseña":http://localhost:4000/api/protegidaAuthorization: Bearer TU_TOKEN_AQUIMONGO_URI=mongodb://localhost:27017/banreservas-app
>> const PORT = process.env.PORT || 4000;
>>
>> });
>>   res.json({ mensaje: 'Acceso permitido solo con token válido', user: req.user });
>> app.get('/api/protegida', authMiddleware, (req, res) => {
>> // Ruta protegida de ejemplo
>>
>> app.use('/api/auth', authRoutes);
>>
>>   .catch(err => console.error(err));
>>   .then(() => console.log('Conectado a MongoDB'))
>> mongoose.connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true })
>>
>> app.use(express.json());
>> app.use(cors());
>> const app = express();
>>
>> const authMiddleware = require('./middlewares/authMiddleware');
>> const authRoutes = require('./routes/auth');
>> const mongoose = require('mongoose');
>> const cors = require('cors');
>> require('dotenv').config();
>> module.exports = authMiddleware;const express = require('express');
>>
>> }
>>   });
>>     next();
>>     req.user = user;
>>     if (err) return res.status(403).json({ error: 'Token inválido' });
>>   jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
>>
>>   if (!token) return res.status(401).json({ error: 'Token no proporcionado' });
>>
>>   const token = authHeader && authHeader.split(' ')[1];
>>   const authHeader = req.headers['authorization'];
>> function authMiddleware(req, res, next) {
>>
>> JWT_SECRET=un_secreto_super_seguroconst jwt = require('jsonwebtoken');
>>     const user = await User.findOne({ usMONGO_URI=mongodb://localhost:27017/banreservas-app
>>     const { username, password } = req.body;
>>   try {
>> router.post('/login', async (req, res) => {
>> // Login de usuario
>>
>> });
>>   }
>>     res.status(400).json({ error: 'No se pudo registrar el usuario' });
>>   } catch (err) {
>>     res.status(201).json({ success: true });
>>     await user.save();
>>     const user = new User({ username, password: hashed });
>>     const hashed = await bcrypt.hash(password, 12);
>>   try {const { username, password } = req.body;
>> router.post('/register', async (req, res) => {
>> const express = require('express');const bcrypt = require('bcrypt');const jwt = require('jsonwebtoken');const User = require('../models/User');const router = express.Router(); Registro de usuario
>> ');

























































































































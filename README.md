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
























































































































Windows PowerShell
Copyright (C) Microsoft Corporation. Todos los derechos reservados.

Instale la versión más reciente de PowerShell para obtener nuevas características y mejoras. https://aka.ms/PSWindows

PS C:\WINDOWS\system32> ^C
PS C:\WINDOWS\system32> dir


    Directorio: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       1/4/2024  12:27 p. m.                0409
d-----       16/8/2025  8:30 p. m.                1033
d-----       15/3/2025  5:13 p. m.                AdvancedInstallers
d-----       28/2/2025  8:26 a. m.                af-ZA
d-----       28/2/2025  8:26 a. m.                am-ET
d-----        1/4/2024  3:26 a. m.                AppLocker
d-----       28/2/2025  8:26 a. m.                ar-SA
d-----       28/2/2025  8:26 a. m.                as-IN
d-----       28/2/2025  8:26 a. m.                az-Latn-AZ
d-----       28/2/2025  8:26 a. m.                be-BY
d-----       28/2/2025  8:26 a. m.                bg-BG
d-----       28/2/2025  8:26 a. m.                bn-IN
d-----       28/2/2025  8:26 a. m.                bs-Latn-BA
d-----        1/4/2024  3:26 a. m.                Bthprops
d-----       28/2/2025  8:26 a. m.                ca-ES
d-----       28/2/2025  8:26 a. m.                ca-ES-valencia
d-----        1/4/2024  3:34 a. m.                catroot
d-----       28/2/2025  8:26 a. m.                chr-CHER-US
d-----       18/6/2025  6:31 p. m.                Com
d-----        1/4/2024  3:34 a. m.                config
d---s-        1/4/2024  3:34 a. m.                Configuration
d-----       28/2/2025  8:26 a. m.                cs-CZ
d-----       28/2/2025  8:26 a. m.                cy-GB
d-----       28/2/2025  8:26 a. m.                da-DK
d-----        1/4/2024  3:26 a. m.                DDFs
d-----       28/2/2025  8:26 a. m.                de-DE
d---s-       28/2/2025  8:29 a. m.                DiagSvcs
d-----        9/3/2025  6:55 p. m.                directx
d-----      30/8/2025  10:59 a. m.                Dism
d-----        1/4/2024  3:26 a. m.                downlevel
d-----      30/8/2025  10:59 a. m.                Drivers
d-----       1/4/2024  12:27 p. m.                DriverStore
d-----       28/2/2025  8:26 a. m.                el-GR
d-----       28/2/2025  8:19 a. m.                en
d-----       28/2/2025  8:26 a. m.                en-GB
d-----      30/8/2025  10:59 a. m.                en-US
d-----       1/4/2024  12:27 p. m.                es
d-----      30/8/2025  10:59 a. m.                es-ES
d-----      30/8/2025  10:59 a. m.                es-MX
d-----       28/2/2025  8:26 a. m.                et-EE
d-----       28/2/2025  8:26 a. m.                eu-ES
d---s-      30/8/2025  10:59 a. m.                F12
d-----       28/2/2025  8:26 a. m.                fa-IR
d-----       28/2/2025  8:26 a. m.                fi-FI
d-----       28/2/2025  8:26 a. m.                fil-PH
d-----       28/2/2025  8:26 a. m.                fr-CA
d-----       28/2/2025  8:26 a. m.                fr-FR
d-----       28/2/2025  8:19 a. m.                FxsTmp
d-----       28/2/2025  8:26 a. m.                ga-IE
d-----       28/2/2025  8:26 a. m.                gd-GB
d-----       28/2/2025  8:26 a. m.                gl-ES
d-----        1/4/2024  3:26 a. m.                GroupPolicy
d-----        1/4/2024  3:26 a. m.                GroupPolicyUsers
d-----       28/2/2025  8:26 a. m.                gu-IN
d-----       28/2/2025  8:26 a. m.                he-IL
d-----       28/2/2025  8:26 a. m.                hi-IN
d-----       28/2/2025  8:26 a. m.                hr-HR
d-----       28/2/2025  8:26 a. m.                hu-HU
d-----       28/2/2025  8:26 a. m.                hy-AM
d-----        1/4/2024  3:26 a. m.                icsxml
d-----       28/2/2025  8:26 a. m.                id-ID
d-----        1/4/2024  3:26 a. m.                IME
d-----        1/4/2024  3:26 a. m.                inetsrv
d-----        1/4/2024  3:26 a. m.                InputMethod
d-----       11/7/2025  3:31 p. m.                InstallShield
d-----        1/4/2024  3:26 a. m.                Ipmi
d-----       28/2/2025  8:26 a. m.                is-IS
d-----       28/2/2025  8:26 a. m.                it-IT
d-----       28/2/2025  8:26 a. m.                ja-JP
d-----       28/2/2025  8:26 a. m.                ka-GE
d-----        1/4/2024  3:26 a. m.                Keywords
d-----       28/2/2025  8:26 a. m.                kk-KZ
d-----       28/2/2025  8:26 a. m.                km-KH
d-----       28/2/2025  8:26 a. m.                kn-IN
d-----       28/2/2025  8:26 a. m.                ko-KR
d-----       28/2/2025  8:26 a. m.                kok-IN
d-----       28/2/2025  8:26 a. m.                lb-LU
d-----        1/4/2024  3:26 a. m.                Licenses
d-----       28/2/2025  8:26 a. m.                lo-LA
d-----       1/4/2024  12:30 p. m.                LogFiles
d-----       28/2/2025  8:26 a. m.                lt-LT
d-----       28/2/2025  8:26 a. m.                lv-LV
d---s-        1/4/2024  3:26 a. m.                lxss
d-----       1/4/2024  12:29 p. m.                MailContactsCalendarSync
d-----       28/2/2025  8:26 a. m.                mi-NZ
d-----      30/8/2025  10:59 a. m.                migration
d-----       18/6/2025  6:31 p. m.                migwiz
d-----       28/2/2025  8:26 a. m.                mk-MK
d-----       28/2/2025  8:26 a. m.                ml-IN
d-----       28/2/2025  8:26 a. m.                mr-IN
d-----       28/2/2025  8:26 a. m.                ms-MY
d-----        1/4/2024  3:26 a. m.                MSDRM
d-----        1/4/2024  3:26 a. m.                Msdtc
d-----       28/2/2025  8:26 a. m.                mt-MT
d-----       1/4/2024  12:27 p. m.                MUI
d-----       28/2/2025  8:26 a. m.                nb-NO
d-----        1/4/2024  3:26 a. m.                NDF
d-----       28/2/2025  8:26 a. m.                ne-NP
d-----        1/4/2024  3:26 a. m.                NetworkList
d-----       28/2/2025  8:26 a. m.                nl-NL
d-----       28/2/2025  8:26 a. m.                nn-NO
d---s-        1/4/2024  3:26 a. m.                Nui
d-----      30/8/2025  10:59 a. m.                oobe
d-----       28/2/2025  8:26 a. m.                or-IN
d-----       28/2/2025  8:26 a. m.                pa-IN
d-----       28/2/2025  8:26 a. m.                PerceptionSimulation
d-----       28/2/2025  8:26 a. m.                pl-PL
d-----       28/2/2025  8:19 a. m.                Printing_Admin_Scripts
d-----       28/2/2025  8:26 a. m.                pt-BR
d-----       28/2/2025  8:26 a. m.                pt-PT
d-----       28/2/2025  8:26 a. m.                qps-ploc
d-----       28/2/2025  8:26 a. m.                qps-plocm
d-----       28/2/2025  8:26 a. m.                quz-PE
d-----        1/4/2024  3:26 a. m.                ras
d-----        1/4/2024  3:26 a. m.                RasToast
d-----        1/4/2024  3:26 a. m.                Recovery
d-----        1/4/2024  3:26 a. m.                restore
d-----       28/2/2025  8:26 a. m.                ro-RO
d-----       28/2/2025  8:26 a. m.                ru-RU
d-----       11/7/2025  3:31 p. m.                setup
d-----        1/4/2024  3:26 a. m.                ShellExperiences
d-----       28/2/2025  8:26 a. m.                sk-SK
d-----       28/2/2025  8:26 a. m.                sl-SI
d-----       28/2/2025  8:19 a. m.                slmgr
d-----        1/4/2024  3:34 a. m.                SMI
d-----        1/4/2024  3:26 a. m.                Speech
d-----        1/4/2024  3:34 a. m.                Speech_OneCore
d-----        1/4/2024  3:26 a. m.                spp
d-----        1/4/2024  3:26 a. m.                sppui
d-----       28/2/2025  8:26 a. m.                sq-AL
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-BA
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-RS
d-----       28/2/2025  8:26 a. m.                sr-Latn-RS
d-----        1/4/2024  3:26 a. m.                sru
d-----       28/2/2025  8:26 a. m.                sv-SE
d-----       1/4/2024  12:27 p. m.                sysprep
d-----       28/2/2025  8:26 a. m.                ta-IN
d-----        1/4/2024  3:34 a. m.                Tasks
d-----       28/2/2025  8:26 a. m.                te-IN
d-----       28/2/2025  8:26 a. m.                th-TH
d-----       28/2/2025  8:26 a. m.                tr-TR
d-----       28/2/2025  8:26 a. m.                tt-RU
d-----       28/2/2025  8:26 a. m.                ug-CN
d-----       28/2/2025  8:26 a. m.                uk-UA
d-----       28/2/2025  8:26 a. m.                ur-PK
d-----       28/2/2025  8:26 a. m.                uz-Latn-UZ
d-----       28/2/2025  8:26 a. m.                vi-VN
d-----      30/8/2025  10:59 a. m.                wbem
d-----       28/2/2025  8:19 a. m.                WCN
d-----        1/4/2024  3:26 a. m.                WindowsPowerShell
d-----      30/8/2025  10:59 a. m.                WinMetadata
d-----       28/2/2025  8:19 a. m.                winrm
d-----       28/2/2025  8:26 a. m.                zh-CN
d-----       28/2/2025  8:26 a. m.                zh-TW
-a----        1/4/2024  3:22 a. m.           2151 12520437.cpx
-a----        1/4/2024  3:22 a. m.           2233 12520850.cpx
-a----      13/8/2025  10:55 a. m.          13208 3bc29097-7317-41d3-93b9-38a48f99d48a_mssrch.dll
-a----        1/4/2024  3:22 a. m.            232 @AppHelpToast.png
-a----        1/4/2024  3:22 a. m.            308 @AudioToastIcon.png
-a----        1/4/2024  3:22 a. m.            330 @EnrollmentToastIcon.png
-a----        1/4/2024  3:22 a. m.           1070 @VpnToastIcon.png
-a----        1/4/2024  3:22 a. m.            691 @WirelessDisplayToast.png
-a----      18/5/2025  10:58 a. m.         363008 aadauthhelper.dll
-a----      13/8/2025  10:55 a. m.        1259520 aadtb.dll
-a----      18/5/2025  10:57 a. m.         186296 aadWamExtension.dll
-a----      18/5/2025  10:57 a. m.         457216 AarSvc.dll
-a----      18/5/2025  10:57 a. m.         327680 AboveLockAppHost.dll
-a----      18/5/2025  10:57 a. m.         244224 accessibilitycpl.dll
-a----      31/3/2024  12:46 p. m.         213504 accountaccessor.dll
-a----      31/3/2024  12:44 p. m.         310784 AccountsRt.dll
-a----      13/8/2025  10:55 a. m.        2530944 AcGenral.dll
-a----      13/8/2025  10:55 a. m.         462336 AcLayers.dll
-a----        1/4/2024  3:22 a. m.           9216 acledit.dll
-a----      18/5/2025  10:57 a. m.         432640 aclui.dll
-a----      13/8/2025  10:55 a. m.         109568 acppage.dll
-a----      13/8/2025  10:55 a. m.         482816 AcSpecfc.dll
-a----       28/2/2025  8:24 a. m.         278528 ActionCenter.dll
-a----       28/2/2025  8:24 a. m.         108544 ActionCenterCPL.dll
-a----       28/2/2025  8:24 a. m.         136192 ActivationClient.dll
-a----      13/8/2025  10:55 a. m.         750080 ActivationManager.dll
-a----        1/4/2024  3:22 a. m.         228864 activeds.dll
-a----        1/4/2024  3:22 a. m.         112128 activeds.tlb
-a----       28/2/2025  8:24 a. m.        1417216 ActiveSyncProvider.dll
-a----      17/6/2025  10:26 a. m.         187904 actxprxy.dll
-a----        1/4/2024  3:22 a. m.          73728 AcWinRT.dll
-a----      17/6/2025  10:27 a. m.          38912 acwow64.dll
-a----       28/2/2025  8:24 a. m.          90112 AcXtrnal.dll
-a----        1/4/2024  3:22 a. m.          45056 AdaptiveCards.dll
-a----       28/2/2025  8:24 a. m.          54272 AddressParser.dll
-a----       14/3/2025  7:58 p. m.         436736 AdmTmpl.dll
-a----      18/5/2025  10:57 a. m.          71680 adprovider.dll
-a----       14/3/2025  7:57 p. m.         104448 adrclient.dll
-a----        1/4/2024  3:22 a. m.         201728 adsldp.dll
-a----       28/2/2025  8:24 a. m.         211968 adsldpc.dll
-a----        1/4/2024  3:22 a. m.          87040 adsmsext.dll
-a----        1/4/2024  3:22 a. m.         292864 adsnt.dll
-a----        8/7/2025  4:26 p. m.         940544 adtschema.dll
-a----        8/7/2025  4:26 p. m.         513960 advapi32.dll
-a----      17/6/2025  10:27 a. m.           2560 advapi32res.dll
-a----        1/4/2024  3:22 a. m.         124416 advpack.dll
-a----        1/4/2024  3:22 a. m.          30720 aeevts.dll
-a----      13/8/2025  10:55 a. m.         538224 aepic.dll
-a----      18/5/2025  10:57 a. m.         793088 agentactivationruntime.dll
-a----       28/2/2025  8:24 a. m.          13824 agentactivationruntimestarter.exe
-a----      18/5/2025  10:57 a. m.         837120 agentactivationruntimewindows.dll
-a----       31/3/2024  3:24 p. m.          18944 amcompat.tlb
-a----        1/4/2024  3:22 a. m.          72192 amsi.dll
-a----        1/4/2024  3:22 a. m.          82944 amstream.dll
-a----        1/4/2024  3:22 a. m.         212992 apds.dll
-a----      31/3/2024  12:47 p. m.          51712 APHostClient.dll
-a----      13/8/2025  10:55 a. m.         138240 ApiSetHost.AppExecutionAlias.dll
-a----      13/8/2025  10:55 a. m.         765552 AppContracts.dll
-a----       28/2/2025  8:23 a. m.         186368 AppExtension.dll
-a----      13/8/2025  10:55 a. m.         705072 apphelp.dll
-a----      18/5/2025  10:57 a. m.          30208 Apphlpdm.dll
-a----       28/2/2025  8:24 a. m.          57448 appidapi.dll
-a----       1/4/2024  12:30 p. m.         323584 AppIdPolicyEngineApi.dll
-a----       28/2/2025  8:24 a. m.          22016 appidtel.exe
-a----        1/4/2024  3:22 a. m.          45056 AppInstallerPrompt.Desktop.dll
-a----      13/8/2025  10:55 a. m.         291840 AppLockerCSP.dll
-a----       1/4/2024  12:30 p. m.         141312 AppManagementConfiguration.dll
-a----       1/4/2024  12:30 p. m.         162816 appmgmts.dll
-a----       1/4/2024  12:30 p. m.         378880 appmgr.dll
-a----      18/5/2025  10:58 a. m.         117760 AppointmentActivation.dll
-a----       28/2/2025  8:24 a. m.         602112 AppointmentApis.dll
-a----        8/7/2025  4:26 p. m.          11264 apprepapi.dll
-a----      13/8/2025  10:55 a. m.         614184 AppResolver.dll
-a----       28/2/2025  8:24 a. m.          27056 AppVClientPS.dll
-a----       28/2/2025  8:24 a. m.         144816 AppVDllSurrogate.exe
-a----        8/7/2025  4:26 p. m.        1282472 AppVEntSubsystems32.dll
-a----       28/2/2025  8:24 a. m.          15280 AppVSentinel.dll
-a----       28/2/2025  8:24 a. m.          19776 AppVTerminator.dll
-a----      13/8/2025  10:55 a. m.         534016 appwiz.cpl
-a----      13/8/2025  10:55 a. m.         353152 AppxAllUserStore.dll
-a----      18/5/2025  10:57 a. m.         215496 AppxApplicabilityEngine.dll
-a----      13/8/2025  10:55 a. m.        1145112 AppXDeploymentClient.dll
-a----      13/8/2025  10:55 a. m.        2167680 AppxPackaging.dll
-a----        1/4/2024  3:22 a. m.           3497 AppxProvisioning.xml
-a----      13/8/2025  10:55 a. m.         345600 AppxSip.dll
-a----      13/8/2025  10:54 a. m.        1237504 archiveint.dll
-a----       28/2/2025  8:24 a. m.          23040 ARP.EXE
-a----        1/4/2024  3:22 a. m.           2560 asferror.dll
-a----        1/4/2024  3:22 a. m.          23968 aspnet_counters.dll
-a----        1/4/2024  3:22 a. m.          54272 AssignedAccessRuntime.dll
-a----        1/4/2024  3:22 a. m.          77312 asycfilt.dll
-a----        1/4/2024  3:22 a. m.          25600 at.exe
-a----      18/5/2025  10:57 a. m.         103424 AtBroker.exe
-a----      18/5/2025  10:57 a. m.          84480 atl.dll
-a----        1/4/2024  3:22 a. m.          41984 atlthunk.dll
-a----      13/8/2025  10:55 a. m.          45568 atmlib.dll
-a----        1/4/2024  3:22 a. m.          19968 attrib.exe
-a----       1/4/2024  12:30 p. m.         247808 audiodev.dll
-a----      13/8/2025  10:55 a. m.        1836752 AudioEng.dll
-a----      13/8/2025  10:55 a. m.         414888 AUDIOKSE.dll
-a----      13/8/2025  10:55 a. m.        1541880 AudioSes.dll
-a----      17/6/2025  10:26 a. m.         127488 AuditNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          34304 auditpol.exe
-a----       28/2/2025  8:24 a. m.          64512 auditpolcore.dll
-a----      17/6/2025  10:26 a. m.          61440 AuditPolicyGPInterop.dll
-a----      17/6/2025  10:26 a. m.          95744 auditpolmsg.dll
-a----       28/2/2025  8:23 a. m.         158720 AuthBroker.dll
-a----      18/5/2025  10:58 a. m.         109568 AuthBrokerUI.dll
-a----      18/5/2025  10:57 a. m.          59392 AuthExt.dll
-a----        8/7/2025  4:26 p. m.         341504 authfwcfg.dll
-a----        1/4/2024  3:22 a. m.          28160 AuthFWGP.dll
-a----      13/8/2025  10:55 a. m.        5446656 AuthFWSnapin.dll
-a----        1/4/2024  3:22 a. m.         113152 AuthFWWizFwk.dll
-a----      13/8/2025  10:55 a. m.         223744 authui.dll
-a----      17/6/2025  10:27 a. m.         191488 authz.dll
-a----        1/4/2024  3:22 a. m.         966144 autochk.exe
-a----      13/8/2025  10:55 a. m.          58880 autofstx.exe
-a----        8/7/2025  4:26 p. m.          53248 AutomaticAppSignInPolicy.dll
-a----      18/5/2025  10:58 a. m.         151552 autopilot.dll
-a----       28/2/2025  8:24 a. m.         157696 autoplay.dll
-a----        1/4/2024  3:22 a. m.          73216 avicap32.dll
-a----        1/4/2024  3:22 a. m.         100864 avifil32.dll
-a----      17/6/2025  10:26 a. m.          30048 avrt.dll
-a----        1/4/2024  3:22 a. m.          41587 azman.msc
-a----       28/2/2025  8:24 a. m.         510464 azroles.dll
-a----        1/4/2024  3:22 a. m.         330240 azroleui.dll
-a----        1/4/2024  3:22 a. m.          26112 AzSqlExt.dll
-a----        1/4/2024  3:22 a. m.          62464 BackgroundMediaPolicy.dll
-a----        1/4/2024  3:22 a. m.          20288 backgroundTaskHost.exe
-a----        1/4/2024  3:22 a. m.          35328 BackgroundTransferHost.exe
-a----       28/2/2025  8:23 a. m.          13312 BamSettingsClient.dll
-a----       28/2/2025  8:24 a. m.         203696 basecsp.dll
-a----      13/8/2025  10:55 a. m.          85504 batmeter.dll
-a----        1/4/2024  3:22 a. m.          82944 bcastdvr.proxy.dll
-a----        1/4/2024  3:22 a. m.          89088 BcastDVRBroker.dll
-a----       28/2/2025  8:24 a. m.         381952 BcastDVRClient.dll
-a----       28/2/2025  8:24 a. m.         201728 BcastDVRCommon.dll
-a----      17/6/2025  10:26 a. m.         115760 bcd.dll
-a----      18/5/2025  10:57 a. m.         304840 BCP47Langs.dll
-a----      18/5/2025  10:57 a. m.         162304 BCP47mrm.dll
-a----      13/8/2025  10:55 a. m.         102312 bcrypt.dll
-a----      13/8/2025  10:55 a. m.         427200 bcryptprimitives.dll
-a----       28/2/2025  8:24 a. m.          88888 bdaplgin.ax
-a----      13/8/2025  10:55 a. m.         108032 bidispl.dll
-a----      13/8/2025  10:55 a. m.        6989824 BingMaps.dll
-a----       28/2/2025  8:24 a. m.         600064 BingOnlineServices.dll
-a----      13/8/2025  10:55 a. m.         343552 BioCredProv.dll
-a----      13/8/2025  10:55 a. m.         280064 BitLockerCsp.dll
-a----        1/4/2024  3:22 a. m.         191488 bitsadmin.exe
-a----       28/2/2025  8:24 a. m.          27648 bitsperf.dll
-a----       28/2/2025  8:24 a. m.          51200 BitsProxy.dll
-a----      13/8/2025  10:55 a. m.         320256 biwinrt.dll
-a----      13/8/2025  10:54 a. m.         182272 BluetoothApis.dll
-a----      17/6/2025  10:26 a. m.          84480 BluetoothOppPushClient.dll
-a----        1/4/2024  3:22 a. m.        3170304 boot.sdi
-a----        1/4/2024  3:22 a. m.          22984 bopomofo.uce
-a----        1/4/2024  3:22 a. m.          16384 BrokerFileDialog.dat
-a----        1/4/2024  3:22 a. m.         102400 BrokerFileDialog.dll
-a----        1/4/2024  3:22 a. m.          45056 browcli.dll
-a----        1/4/2024  3:22 a. m.          12288 browseui.dll
-a----      13/8/2025  10:55 a. m.         909824 BTAGService.dll
-a----      18/5/2025  10:57 a. m.         213504 bthprops.cpl
-a----      18/5/2025  10:57 a. m.         114688 BthRadioMedia.dll
-a----      13/8/2025  10:55 a. m.         151040 BthTelemetry.dll
-a----      17/6/2025  10:26 a. m.          38400 bthudtask.exe
-a----       28/2/2025  8:24 a. m.         125440 btpanui.dll
-a----        1/4/2024  3:22 a. m.          57856 BWContextHandler.dll
-a----       28/2/2025  8:23 a. m.          71168 ByteCodeGenerator.exe
-a----        8/7/2025  4:26 p. m.          87040 cabapi.dll
-a----        1/4/2024  3:22 a. m.         123928 cabinet.dll
-a----      13/8/2025  10:55 a. m.         176128 cabview.dll
-a----        1/4/2024  3:22 a. m.          28160 cacls.exe
-a----       28/2/2025  8:24 a. m.          26624 calc.exe
-a----      13/8/2025  10:55 a. m.          77312 CallButtons.dll
-a----      17/6/2025  10:26 a. m.          15360 CallButtons.ProxyStub.dll
-a----        1/4/2024  3:22 a. m.         146944 CallHistoryClient.dll
-a----        1/4/2024  3:22 a. m.          97280 CameraCaptureUI.dll
-a----       1/4/2024  12:30 p. m.          34120 CameraSettingsUIHost.exe
-a----        1/4/2024  3:22 a. m.          23184 camext.dll
-a----      13/8/2025  10:55 a. m.         344064 CapabilityAccessManagerClient.dll
-a----      17/6/2025  10:26 a. m.         306368 capauthz.dll
-a----      18/5/2025  10:57 a. m.          75776 capiprovider.dll
-a----        1/4/2024  3:22 a. m.          20992 capisp.dll
-a----       1/4/2024  12:30 p. m.          91648 CastingShellExt.dll
-a----        1/4/2024  3:22 a. m.         395776 catsrv.dll
-a----        1/4/2024  3:22 a. m.          24064 catsrvps.dll
-a----        1/4/2024  3:22 a. m.         419328 catsrvut.dll
-a----       28/2/2025  8:24 a. m.          72192 cca.dll
-a----        1/4/2024  3:22 a. m.         857088 cdosys.dll
-a----      13/8/2025  10:55 a. m.        5165568 cdp.dll
-a----      13/8/2025  10:55 a. m.        2422784 cdprt.dll
-a----        1/4/2024  3:22 a. m.         212992 cemapi.dll
-a----        1/4/2024  3:22 a. m.          33280 cero.rs
-a----      13/8/2025  10:55 a. m.         714752 certca.dll
-a----      13/8/2025  10:55 a. m.         397312 certcli.dll
-a----        8/7/2025  4:26 p. m.          39424 certCredProvider.dll
-a----       28/2/2025  8:24 a. m.          56320 certenc.dll
-a----      13/8/2025  10:55 a. m.        2461696 CertEnroll.dll
-a----      13/8/2025  10:55 a. m.          84992 CertEnrollCtrl.exe
-a----      13/8/2025  10:55 a. m.         338944 CertEnrollUI.dll
-a----        1/4/2024  3:22 a. m.          63081 certlm.msc
-a----        1/4/2024  3:22 a. m.        2009600 certmgr.dll
-a----        1/4/2024  3:22 a. m.          63070 certmgr.msc
-a----        1/4/2024  3:22 a. m.          57344 CertPKICmdlet.dll
-a----      18/5/2025  10:58 a. m.         146432 CertPolEng.dll
-a----      13/8/2025  10:55 a. m.         406528 certreq.exe
-a----      13/8/2025  10:55 a. m.        1307136 certutil.exe
-a----       1/4/2024  12:30 p. m.         241664 cewmdm.dll
-a----       28/2/2025  8:24 a. m.          67072 cfgbkend.dll
-a----      17/6/2025  10:26 a. m.         268656 cfgmgr32.dll
-a----        1/4/2024  3:22 a. m.          36272 cfmifs.dll
-a----        8/7/2025  4:26 p. m.          10240 cfmifsproxy.dll
-a----      13/8/2025  10:55 a. m.        5850112 Chakra.dll
-a----      18/5/2025  10:58 a. m.         131072 Chakradiag.dll
-a----       14/3/2025  7:58 p. m.         123392 Chakrathunk.dll
-a----      13/8/2025  10:55 a. m.         257536 charmap.exe
-a----        1/4/2024  3:22 a. m.         110592 chartv.dll
-a----       28/2/2025  8:24 a. m.         531968 ChatApis.dll
-a----        1/4/2024  3:22 a. m.          12800 chcp.com
-a----       28/2/2025  8:24 a. m.          36352 CheckNetIsolation.exe
-a----        1/4/2024  3:22 a. m.          23552 chkdsk.exe
-a----        1/4/2024  3:22 a. m.          19968 chkntfs.exe
-a----        1/4/2024  3:22 a. m.          28672 choice.exe
-a----        1/4/2024  3:22 a. m.         167640 chs_singlechar_pinyin.dat
-a----        1/4/2024  3:22 a. m.          11264 CHxReadingStringIME.dll
-a----        8/7/2025  4:26 p. m.         164352 cic.dll
-a----        1/4/2024  3:22 a. m.          42496 cipher.exe
-a----       1/4/2024  12:30 p. m.          33280 CIWmi.dll
-a----        1/4/2024  3:22 a. m.         519504 clbcatq.dll
-a----        8/7/2025  4:26 p. m.         145920 cldapi.dll
-a----        8/7/2025  4:26 p. m.         265728 cleanmgr.exe
-a----      13/8/2025  10:55 a. m.          72704 clfsw32.dll
-a----        1/4/2024  3:22 a. m.          80896 cliconfg.dll
-a----        1/4/2024  3:22 a. m.          29184 cliconfg.exe
-a----        1/4/2024  3:22 a. m.          37376 cliconfg.rll
-a----        1/4/2024  3:22 a. m.          25600 clip.exe
-a----      18/5/2025  10:58 a. m.         169984 ClipboardServer.dll
-a----       28/2/2025  8:24 a. m.         196912 Clipc.dll
-a----      13/8/2025  10:55 a. m.        1236896 CloudExperienceHostCommon.dll
-a----      18/5/2025  10:57 a. m.         212384 CloudExperienceHostUser.dll
-a----      18/5/2025  10:57 a. m.          72368 CloudNotifications.exe
-a----        1/4/2024  3:22 a. m.          14336 clrhost.dll
-a----      13/8/2025  10:55 a. m.        1034752 clusapi.dll
-a----        1/4/2024  3:22 a. m.          33792 cmcfg32.dll
-a----      13/8/2025  10:55 a. m.         286208 cmd.exe
-a----      18/5/2025  10:57 a. m.          34304 cmdext.dll
-a----        1/4/2024  3:22 a. m.         495616 cmdial32.dll
-a----        1/4/2024  3:22 a. m.          17920 cmdkey.exe
-a----        1/4/2024  3:22 a. m.          47616 cmdl32.exe
-a----      17/6/2025  10:26 a. m.          24576 cmgrcspps.dll
-a----        8/7/2025  4:26 p. m.         193936 cmifw.dll
-a----       28/2/2025  8:24 a. m.          31232 cmintegrator.dll
-a----        1/4/2024  3:22 a. m.          33792 cmlua.dll
-a----      13/8/2025  10:55 a. m.          90624 cmmon32.exe
-a----        1/4/2024  3:22 a. m.          24576 cmpbk32.dll
-a----        1/4/2024  3:22 a. m.          89600 cmstp.exe
-a----        1/4/2024  3:22 a. m.          16384 cmstplua.dll
-a----        1/4/2024  3:22 a. m.          46592 cmutil.dll
-a----        1/4/2024  3:22 a. m.         105472 cngcredui.dll
-a----      18/5/2025  10:57 a. m.          78848 cngprovider.dll
-a----        1/4/2024  3:22 a. m.          35840 cnvfat.dll
-a----        1/4/2024  3:22 a. m.          27648 cob-au.rs
-a----        1/4/2024  3:22 a. m.          70144 colbact.dll
-a----        8/7/2025  4:26 p. m.         206144 COLORCNV.DLL
-a----       28/2/2025  8:24 a. m.          86528 colorcpl.exe
-a----      13/8/2025  10:55 a. m.         136192 colorui.dll
-a----      13/8/2025  10:55 a. m.        2675976 combase.dll
-a----        1/4/2024  3:22 a. m.           8704 comcat.dll
-a----        8/7/2025  4:26 p. m.         584576 comctl32.dll
-a----      13/8/2025  10:55 a. m.         738304 comdlg32.dll
-a----        1/4/2024  3:22 a. m.         124118 comexp.msc
-a----      18/5/2025  10:57 a. m.         388040 coml2.dll
-a----        1/4/2024  3:22 a. m.          24064 comp.exe
-a----        1/4/2024  3:22 a. m.          43008 compact.exe
-a----        1/4/2024  3:22 a. m.         113256 compmgmt.msc
-a----        1/4/2024  3:22 a. m.           8960 compobj.dll
-a----      18/5/2025  10:57 a. m.         104960 ComposableShellProxyStub.dll
-a----      13/8/2025  10:55 a. m.         192184 CompPkgSup.dll
-a----       28/2/2025  8:24 a. m.         101376 compstui.dll
-a----        1/4/2024  3:22 a. m.          47616 ComputerDefaults.exe
-a----       28/2/2025  8:24 a. m.         117760 comrepl.dll
-a----      17/6/2025  10:26 a. m.           2560 comres.dll
-a----        1/4/2024  3:22 a. m.         233984 comsnap.dll
-a----       28/2/2025  8:24 a. m.        1364480 comsvcs.dll
-a----        1/4/2024  3:22 a. m.         631808 comuid.dll
-a----       11/6/2025  5:25 a. m.         259688 concrt140.dll
-a----      20/10/2024  3:58 p. m.         570936 concrt140d.dll
-a----      18/5/2025  10:57 a. m.          69632 ConfigureExpandedStorage.dll
-a----        1/4/2024  3:22 a. m.         256512 connect.dll
-a----        1/4/2024  3:22 a. m.          41984 ConnectedAccountState.dll
-a----       28/2/2025  8:24 a. m.         143872 console.dll
-a----      13/8/2025  10:55 a. m.         299520 ConsoleLogon.dll
-a----        8/7/2025  4:26 p. m.          81920 ContactActivation.dll
-a----       28/2/2025  8:24 a. m.         784896 ContactApis.dll
-a----      13/8/2025  10:55 a. m.         246272 container.dll
-a----      13/8/2025  10:55 a. m.        1397632 ContentDeliveryManager.Utilities.dll
-a----      17/6/2025  10:26 a. m.          99840 control.exe
-a----        1/4/2024  6:54 p. m.         275448 ControlLib32.dll
-a----        1/4/2024  3:22 a. m.          18944 convert.exe
-ar---      18/5/2025  10:58 a. m.         175168 coreglobconfig.dll
-a----      18/5/2025  10:57 a. m.         263680 CoreMas.dll
-a----      17/6/2025  10:26 a. m.         894120 CoreMessaging.dll
-a----       1/4/2024  12:30 p. m.          19968 CoreMmRes.dll
-a----       28/2/2025  8:24 a. m.         155064 CorePrivacySettingsStore.dll
-a----      17/6/2025  10:26 a. m.         466944 CoreShellAPI.dll
-a----      13/8/2025  10:55 a. m.        2708088 CoreUIComponents.dll
-a----        8/7/2025  4:26 p. m.          72704 correngine.dll
-a----      13/8/2025  10:55 a. m.         428544 CPFilters.dll
-a----        8/7/2025  4:26 p. m.         163240 CredentialUIBroker.exe
-a----        1/4/2024  3:22 a. m.          88576 CredProv2faHelper.dll
-a----      17/6/2025  10:26 a. m.          51712 CredProvCommonCore.dll
-a----        8/7/2025  4:26 p. m.         525824 CredProvDataModel.dll
-a----      13/8/2025  10:55 a. m.         105472 CredProvHelper.dll
-a----      13/8/2025  10:55 a. m.         349184 credprovhost.dll
-a----      13/8/2025  10:55 a. m.         327680 credprovs.dll
-a----      13/8/2025  10:55 a. m.         161792 credprovslegacy.dll
-a----        8/7/2025  4:26 p. m.          20480 credssp.dll
-a----      18/5/2025  10:57 a. m.          66560 credui.dll
-a----       14/3/2025  7:57 p. m.          31744 credwiz.exe
-a----        1/4/2024  3:22 a. m.         149019 crtdll.dll
-a----      13/8/2025  10:55 a. m.        1066600 crypt32.dll
-a----      13/8/2025  10:55 a. m.          33160 cryptbase.dll
-a----       28/2/2025  8:24 a. m.          26624 cryptdlg.dll
-a----        1/4/2024  3:22 a. m.          59904 cryptdll.dll
-a----        1/4/2024  3:22 a. m.          60416 cryptext.dll
-a----      18/5/2025  10:57 a. m.         170008 cryptnet.dll
-a----      13/8/2025  10:55 a. m.         389632 cryptngc.dll
-a----      18/5/2025  10:57 a. m.        1639400 cryptoss.dll
-a----        1/4/2024  3:22 a. m.         256512 CryptoWinRT.dll
-a----      13/8/2025  10:55 a. m.          77032 cryptsp.dll
-a----        1/4/2024  3:22 a. m.          53248 crypttpmeksvc.dll
-a----      18/5/2025  10:57 a. m.         296960 cryptui.dll
-a----        1/4/2024  3:22 a. m.         107008 cryptuiwizard.dll
-a----       28/2/2025  8:23 a. m.         101712 cryptxml.dll
-a----        1/4/2024  3:22 a. m.          41472 cscapi.dll
-a----        1/4/2024  3:22 a. m.          23040 cscdll.dll
-a----      18/5/2025  10:58 a. m.         197632 cscobj.dll
-a----      13/8/2025  10:55 a. m.         176640 cscript.exe
-a----        1/4/2024  3:22 a. m.          40448 csrr.rs
-a----        8/7/2025  4:26 p. m.          73956 ctac.json
-a----      18/5/2025  10:58 a. m.          38400 ctfmon.exe
-a----        1/4/2024  3:22 a. m.          27136 ctl3d32.dll
-a----        1/4/2024  3:22 a. m.          75264 cttune.exe
-a----        1/4/2024  3:22 a. m.          35840 cttunesvr.exe
-a----      13/8/2025  10:54 a. m.         633432 curl.exe
-a----        1/4/2024  3:22 a. m.         225792 C_G18030.DLL
-a----        1/4/2024  3:22 a. m.          12800 c_GSM7.DLL
-a----        1/4/2024  3:22 a. m.          14848 C_IS2022.DLL
-a----        1/4/2024  3:22 a. m.          12800 C_ISCII.DLL
-a----      13/8/2025  10:55 a. m.        5387104 d2d1.dll
-a----        1/4/2024  3:22 a. m.        1063424 d3d10.dll
-a----       28/2/2025  8:24 a. m.          34816 d3d10core.dll
-a----      18/5/2025  10:57 a. m.         339936 d3d10level9.dll
-a----      13/8/2025  10:55 a. m.        7089592 d3d10warp.dll
-a----       28/2/2025  8:24 a. m.         156672 d3d10_1.dll
-a----       28/2/2025  8:24 a. m.          35840 d3d10_1core.dll
-a----      13/8/2025  10:55 a. m.        2058320 d3d11.dll
-a----        8/7/2025  4:26 p. m.         461312 d3d11on12.dll
-a----      18/5/2025  10:57 a. m.         101288 D3D12.dll
-a----      13/8/2025  10:55 a. m.        2161120 D3D12Core.dll
-a----      13/8/2025  10:55 a. m.         740864 d3d8.dll
-a----        8/7/2025  4:26 p. m.          13312 d3d8thk.dll
-a----      13/8/2025  10:55 a. m.        1567112 d3d9.dll
-a----      13/8/2025  10:55 a. m.         611840 d3d9on12.dll
-a----       12/3/2007  4:42 p. m.        1123696 D3DCompiler_33.dll
-a----       16/5/2007  4:45 p. m.        1124720 D3DCompiler_34.dll
-a----       19/7/2007  6:14 p. m.        1358192 D3DCompiler_35.dll
-a----      12/10/2007  3:14 p. m.        1374232 D3DCompiler_36.dll
-a----        5/3/2008  3:56 p. m.        1420824 D3DCompiler_37.dll
-a----       30/5/2008  2:11 p. m.        1491992 D3DCompiler_38.dll
-a----      10/7/2008  11:00 a. m.        1493528 D3DCompiler_39.dll
-a----      15/10/2008  6:22 a. m.        2036576 D3DCompiler_40.dll
-a----        9/3/2009  3:27 p. m.        1846632 D3DCompiler_41.dll
-a----        4/9/2009  5:29 p. m.        1974616 D3DCompiler_42.dll
-a----      26/5/2010  11:41 a. m.        2106216 D3DCompiler_43.dll
-a----        8/7/2025  4:26 p. m.        4091904 D3DCompiler_47.dll
-a----        4/9/2009  5:29 p. m.        5501792 d3dcsx_42.dll
-a----      26/5/2010  11:41 a. m.        1868128 d3dcsx_43.dll
-a----      17/6/2025  10:26 a. m.         329728 d3dim.dll
-a----      17/6/2025  10:26 a. m.         404992 d3dim700.dll
-a----      17/6/2025  10:26 a. m.         596480 d3dramp.dll
-a----      18/5/2025  10:57 a. m.         128704 D3DSCache.dll
-a----      29/11/2006  1:06 p. m.         440080 d3dx10.dll
-a----       15/3/2007  4:57 p. m.         443752 d3dx10_33.dll
-a----       16/5/2007  4:45 p. m.         443752 d3dx10_34.dll
-a----       19/7/2007  6:14 p. m.         444776 d3dx10_35.dll
-a----       2/10/2007  9:56 a. m.         444776 d3dx10_36.dll
-a----       5/2/2008  11:07 p. m.         462864 d3dx10_37.dll
-a----       30/5/2008  2:11 p. m.         467984 d3dx10_38.dll
-a----      10/7/2008  11:01 a. m.         467984 d3dx10_39.dll
-a----      15/10/2008  6:22 a. m.         452440 d3dx10_40.dll
-a----        9/3/2009  3:27 p. m.         453456 d3dx10_41.dll
-a----        4/9/2009  5:29 p. m.         453456 d3dx10_42.dll
-a----      26/5/2010  11:41 a. m.         470880 d3dx10_43.dll
-a----        4/9/2009  5:29 p. m.         235344 d3dx11_42.dll
-a----      26/5/2010  11:41 a. m.         248672 d3dx11_43.dll
-a----        5/2/2005  7:45 p. m.        2222800 d3dx9_24.dll
-a----       18/3/2005  5:19 p. m.        2337488 d3dx9_25.dll
-a----       26/5/2005  3:34 p. m.        2297552 d3dx9_26.dll
-a----       22/7/2005  7:59 p. m.        2319568 d3dx9_27.dll
-a----       5/12/2005  6:09 p. m.        2323664 d3dx9_28.dll
-a----        3/2/2006  8:43 a. m.        2332368 d3dx9_29.dll
-a----      31/3/2006  12:40 p. m.        2388176 d3dx9_30.dll
-a----       28/9/2006  4:05 p. m.        2414360 d3dx9_31.dll
-a----      29/11/2006  1:06 p. m.        3426072 d3dx9_32.dll
-a----       12/3/2007  4:42 p. m.        3495784 d3dx9_33.dll
-a----       16/5/2007  4:45 p. m.        3497832 d3dx9_34.dll
-a----       19/7/2007  6:14 p. m.        3727720 d3dx9_35.dll
-a----      12/10/2007  3:14 p. m.        3734536 d3dx9_36.dll
-a----        5/3/2008  3:56 p. m.        3786760 D3DX9_37.dll
-a----       30/5/2008  2:11 p. m.        3850760 D3DX9_38.dll
-a----      10/7/2008  11:00 a. m.        3851784 D3DX9_39.dll
-a----      15/10/2008  6:22 a. m.        4379984 D3DX9_40.dll
-a----        9/3/2009  3:27 p. m.        4178264 D3DX9_41.dll
-a----        4/9/2009  5:29 p. m.        1892184 D3DX9_42.dll
-a----      26/5/2010  11:41 a. m.        1998168 D3DX9_43.dll
-a----        1/4/2024  3:22 a. m.          58880 d3dxof.dll
-a----        1/4/2024  3:22 a. m.           9216 dabapi.dll
-a----       14/3/2025  7:58 p. m.         273408 DaOtpCredentialProvider.dll
-a----        1/4/2024  3:22 a. m.          62464 dataclen.dll
-a----      17/6/2025  10:26 a. m.         293376 DataExchange.dll
-a----        1/4/2024  3:22 a. m.          81408 davclnt.dll
-a----        1/4/2024  3:22 a. m.          22528 davhlpr.dll
-a----       28/2/2025  8:24 a. m.         329728 DavSyncProvider.dll
-a----      13/8/2025  10:55 a. m.         876032 daxexec.dll
-a----      13/8/2025  10:55 a. m.         206336 dbgcore.dll
-a----        1/4/2024  3:22 a. m.        6097408 dbgeng.dll
-a----      17/6/2025  10:26 a. m.        1851808 dbghelp.dll
-a----        1/4/2024  3:22 a. m.         720896 DbgModel.dll
-a----        1/4/2024  3:22 a. m.         109568 dbnetlib.dll
-a----        1/4/2024  3:22 a. m.          19968 dbnmpntw.dll
-a----      18/5/2025  10:57 a. m.         105472 dccw.exe
-a----       28/2/2025  8:24 a. m.          12288 dciman32.dll
-a----        1/4/2024  3:22 a. m.          10752 dcomcnfg.exe
-a----      13/8/2025  10:55 a. m.        1671984 dcomp.dll
-a----        1/4/2024  3:22 a. m.          27056 DDACLSys.dll
-a----      13/8/2025  10:55 a. m.         321536 ddisplay.dll
-a----        1/4/2024  3:22 a. m.          41472 ddodiag.exe
-a----        1/4/2024  3:22 a. m.          11776 DDOIProxy.dll
-a----        1/4/2024  3:22 a. m.          42824 DDORes.dll
-a----      13/8/2025  10:55 a. m.         541696 ddraw.dll
-a----        8/7/2025  4:26 p. m.          43008 ddrawex.dll
-a----        1/4/2024  3:22 a. m.           4802 DefaultAccountTile.png
-a----        1/4/2024  3:22 a. m.          20240 DefaultDeviceManager.dll
-a----        1/4/2024  3:22 a. m.          22016 DefaultPrinterProvider.dll
-a----        1/4/2024  3:22 a. m.          25600 delegatorprovider.dll
-a----      18/5/2025  10:57 a. m.         202752 desk.cpl
-a----        1/4/2024  3:22 a. m.          41984 DesktopShellAppStateContract.dll
-a----        1/4/2024  3:22 a. m.         103392 DevDispItemProvider.dll
-a----       28/2/2025  8:24 a. m.         102416 devenum.dll
-a----      18/5/2025  10:57 a. m.         211832 deviceaccess.dll
-a----      18/5/2025  10:58 a. m.          79072 deviceassociation.dll
-a----      13/8/2025  10:55 a. m.         223232 DeviceCenter.dll
-a----      18/5/2025  10:58 a. m.          56320 DeviceCredential.dll
-a----        1/4/2024  3:22 a. m.          31232 DeviceDisplayStatusManager.dll
-a----      13/8/2025  10:55 a. m.        2534400 DeviceFlows.DataModel.dll
-a----      13/8/2025  10:55 a. m.         226304 devicengccredprov.dll
-a----       28/2/2025  8:24 a. m.         260096 DevicePairing.dll
-a----      17/6/2025  10:26 a. m.          93184 DevicePairingFolder.dll
-a----      18/5/2025  10:56 a. m.          21504 DevicePairingProxy.dll
-a----        1/4/2024  3:22 a. m.          90624 DevicePairingWizard.exe
-a----       28/2/2025  8:24 a. m.          76720 DeviceReactivation.dll
-a----      13/8/2025  10:55 a. m.          91136 DeviceSetupStatusProvider.dll
-a----        1/4/2024  3:22 a. m.          12800 DeviceUxRes.dll
-a----        1/4/2024  3:22 a. m.         145622 devmgmt.msc
-a----        8/7/2025  4:26 p. m.         863232 devmgr.dll
-a----        1/4/2024  3:22 a. m.         143032 devobj.dll
-a----       28/2/2025  8:24 a. m.          58368 devrtl.dll
-a----       14/3/2025  7:57 p. m.         102912 dfrgui.exe
-a----        1/4/2024  3:22 a. m.          45568 dfscli.dll
-a----       28/2/2025  8:24 a. m.        1205248 dfshim.dll
-a----        1/4/2024  3:22 a. m.          65536 DfsShlEx.dll
-a----      13/8/2025  10:55 a. m.          31632 dhcpcmonitor.dll
-a----      13/8/2025  10:55 a. m.         368016 dhcpcore.dll
-a----      13/8/2025  10:55 a. m.         257408 dhcpcore6.dll
-a----      13/8/2025  10:55 a. m.         103296 dhcpcsvc.dll
-a----      13/8/2025  10:55 a. m.          88448 dhcpcsvc6.dll
-a----        1/4/2024  3:22 a. m.         143360 dhcpsapi.dll
-a----       28/2/2025  8:24 a. m.          54272 diagnosticdataquery.dll
-a----      13/8/2025  10:55 a. m.          38824 DiagnosticDataSettings.dll
-a----        1/4/2024  3:22 a. m.          91648 DiagnosticInvoker.dll
-a----       28/2/2025  8:24 a. m.         169472 dialclient.dll
-a----      17/6/2025  10:27 a. m.          33280 dialer.exe
-a----       28/2/2025  8:24 a. m.          45056 DialogBlockerProc.dll
-a----      18/5/2025  10:57 a. m.         363520 DictationManager.dll
-a----      18/5/2025  10:57 a. m.         356864 difxapi.dll
-a----      13/8/2025  10:55 a. m.          90624 dimsjob.dll
-a----      18/5/2025  10:57 a. m.          62976 dimsroam.dll
-a----       28/2/2025  8:24 a. m.         141824 dinput.dll
-a----       28/2/2025  8:24 a. m.         176640 dinput8.dll
-a----        1/4/2024  3:22 a. m.          20992 Direct2DDesktop.dll
-a----      13/8/2025  10:55 a. m.         517096 directmanipulation.dll
-a----        1/4/2024  3:22 a. m.        5132720 directml.dll
-a----       14/3/2025  7:57 p. m.         107984 directsr.dll
-a----      13/8/2025  10:55 a. m.         344048 directxdatabasehelper.dll
-a----        1/4/2024  3:22 a. m.          47682 diskmgmt.msc
-a----        1/4/2024  3:22 a. m.         153600 diskpart.exe
-a----        1/4/2024  3:22 a. m.          22016 diskperf.exe
-a----        1/4/2024  3:22 a. m.          47616 diskusage.exe
-a----        1/4/2024  3:22 a. m.         237984 Dism.exe
-a----      13/8/2025  10:55 a. m.         934272 DismApi.dll
-a----      13/8/2025  10:55 a. m.         456192 DispBroker.dll
-a----       28/2/2025  8:24 a. m.          15360 dispex.dll
-a----        1/4/2024  3:22 a. m.         141312 Display.dll
-a----       14/3/2025  7:57 p. m.         112128 DisplayManager.dll
-a----        1/4/2024  3:22 a. m.          14336 djctq.rs
-a----        1/4/2024  3:22 a. m.          20800 dllhost.exe
-a----        1/4/2024  3:22 a. m.          11264 dllhst3g.exe
-a----        8/7/2025  4:26 p. m.         286720 dlnashext.dll
-a----       14/3/2025  7:57 p. m.           6656 DMAlertListener.ProxyStub.dll
-a----       14/3/2025  7:57 p. m.          55296 DmApiSetExtImplDesktop.dll
-a----      17/6/2025  10:26 a. m.           2560 DMAppsRes.dll
-a----      18/5/2025  10:57 a. m.          59392 dmband.dll
-a----       14/3/2025  7:57 p. m.         114688 dmcfgutils.dll
-a----      13/8/2025  10:55 a. m.         440112 dmcmnutils.dll
-a----        1/4/2024  3:22 a. m.          11776 dmcommandlineutils.dll
-a----       28/2/2025  8:24 a. m.          76800 dmcompos.dll
-a----      17/6/2025  10:26 a. m.         303616 dmdlgs.dll
-a----        1/4/2024  3:22 a. m.         216576 dmdskmgr.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres2.dll
-a----      13/8/2025  10:55 a. m.         894976 dmenrollengine.dll
-a----      18/5/2025  10:57 a. m.         233984 dmime.dll
-a----      17/6/2025  10:26 a. m.          22016 dmintf.dll
-a----        1/4/2024  3:22 a. m.          12288 dmiso8601utils.dll
-a----      17/6/2025  10:26 a. m.          66048 dmloader.dll
-a----       28/2/2025  8:24 a. m.          45568 dmocx.dll
-a----        1/4/2024  3:22 a. m.          24064 dmoleaututils.dll
-a----        1/4/2024  3:22 a. m.          34816 dmprocessxmlfiltered.dll
-a----       14/3/2025  7:57 p. m.          21504 dmpushproxy.dll
-a----       14/3/2025  7:57 p. m.        2986456 DMRCDecoder.dll
-a----      18/5/2025  10:57 a. m.         120832 dmscript.dll
-a----       28/2/2025  8:24 a. m.         123904 dmstyle.dll
-a----       28/2/2025  8:24 a. m.         117248 dmsynth.dll
-a----      17/6/2025  10:26 a. m.         148480 dmusic.dll
-a----      17/6/2025  10:26 a. m.          22016 dmutil.dll
-a----        1/4/2024  3:22 a. m.         159232 dmvdsitf.dll
-a----       28/2/2025  8:24 a. m.         115200 dmview.ocx
-a----      18/5/2025  10:57 a. m.         111104 dmxmlhelputils.dll
-a----      13/8/2025  10:55 a. m.         901832 dnsapi.dll
-a----      13/8/2025  10:55 a. m.         139672 dnscmmc.dll
-a----        1/4/2024  3:22 a. m.          36352 docprop.dll
-a----      13/8/2025  10:55 a. m.        1016024 DolbyDecMFT.dll
-a----      17/6/2025  10:26 a. m.          38264 DolbyDecMFT_redirect.dll
-a----        1/4/2024  3:22 a. m.          16896 doskey.exe
-a----      17/6/2025  10:26 a. m.         138240 dot3api.dll
-a----        1/4/2024  3:22 a. m.          56832 dot3cfg.dll
-a----      18/5/2025  10:57 a. m.          80896 dot3gpclnt.dll
-a----      13/8/2025  10:55 a. m.         300544 dot3gpui.dll
-a----       28/2/2025  8:24 a. m.          85504 dot3msm.dll
-a----        1/4/2024  3:22 a. m.         294912 dot3ui.dll
-a----        1/4/2024  3:22 a. m.          13824 dpapi.dll
-a----        1/4/2024  3:22 a. m.          73728 dpapimig.exe
-a----      18/5/2025  10:57 a. m.          70656 dpapiprovider.dll
-a----        1/4/2024  3:22 a. m.          77824 DpiScaling.exe
-a----       17/6/2025  3:46 p. m.          23040 dplaysvr.exe
-a----       17/6/2025  3:47 p. m.         226816 dplayx.dll
-a----       17/6/2025  3:47 p. m.          27136 dpmodemx.dll
-a----       17/6/2025  3:46 p. m.           5120 dpnaddr.dll
-a----       17/6/2025  3:47 p. m.          63488 dpnathlp.dll
-a----       17/6/2025  3:47 p. m.         401408 dpnet.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhpast.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhupnp.dll
-a----       17/6/2025  3:47 p. m.           5120 dpnlobby.dll
-a----       17/6/2025  3:47 p. m.          23040 dpnsvr.exe
-a----       17/6/2025  3:47 p. m.          48640 dpwsockx.dll
-a----        8/7/2025  4:26 p. m.         861072 dpx.dll
-a----        1/4/2024  3:22 a. m.          42496 DragDropExperienceDataExchangeDelegated.dll
-a----      17/6/2025  10:26 a. m.          68608 driverquery.exe
-a----        1/4/2024  3:22 a. m.          22016 drprov.dll
-a----      13/8/2025  10:55 a. m.         198656 drvsetup.dll
-a----      13/8/2025  10:55 a. m.        1215888 drvstore.dll
-a----       28/2/2025  8:24 a. m.          40448 dsauth.dll
-a----        1/4/2024  3:22 a. m.         144384 DscCoreConfProv.dll
-a----       28/2/2025  8:23 a. m.          42928 dsclient.dll
-a----      18/5/2025  10:57 a. m.         157184 dsdmo.dll
-a----        1/4/2024  3:22 a. m.         110080 dskquota.dll
-a----        1/4/2024  3:22 a. m.         199168 dskquoui.dll
-a----      17/6/2025  10:26 a. m.         458752 dsound.dll
-a----        1/4/2024  3:22 a. m.          23552 dsparse.dll
-a----        1/4/2024  3:22 a. m.         153088 dsprop.dll
-a----       28/2/2025  8:23 a. m.         154112 dsquery.dll
-a----      13/8/2025  10:55 a. m.        1270640 dsreg.dll
-a----        1/4/2024  3:22 a. m.          26328 dsrole.dll
-a----        1/4/2024  3:24 a. m.         215943 dssec.dat
-a----        1/4/2024  3:22 a. m.          49664 dssec.dll
-a----      17/6/2025  10:26 a. m.         138992 dssenh.dll
-a----        1/4/2024  3:22 a. m.         136192 Dsui.dll
-a----        1/4/2024  3:22 a. m.          73728 dsuiext.dll
-a----      17/6/2025  10:26 a. m.          48128 dswave.dll
-a----      18/5/2025  10:58 a. m.         105472 dtdump.exe
-a----      17/6/2025  10:26 a. m.          77312 dtsh.dll
-a----      17/6/2025  10:26 a. m.        1474560 dui70.dll
-a----      13/8/2025  10:55 a. m.         544768 duser.dll
-a----        1/4/2024  3:22 a. m.          42496 dusmapi.dll
-a----        1/4/2024  3:22 a. m.          12800 dvdplay.exe
-a----      13/8/2025  10:55 a. m.         152456 dwmapi.dll
-a----        8/7/2025  4:26 p. m.        2143744 DWrite.dll
-a----      18/5/2025  10:57 a. m.         206848 DWWIN.EXE
-a----      13/8/2025  10:55 a. m.         235648 DXCore.dll
-a----      13/8/2025  10:55 a. m.         307200 dxdiag.exe
-a----      13/8/2025  10:55 a. m.         432640 dxdiagn.dll
-a----      13/8/2025  10:55 a. m.        1061528 dxgi.dll
-a----        1/4/2024  3:22 a. m.        1155504 dxilconv.dll
-a----      17/6/2025  10:26 a. m.           5632 dxmasf.dll
-a----        1/4/2024  3:22 a. m.         256000 DxpTaskSync.dll
-a----        1/4/2024  3:22 a. m.         403968 dxtmsft.dll
-a----        1/4/2024  3:22 a. m.         268800 dxtrans.dll
-a----      17/6/2025  10:26 a. m.         134392 dxva2.dll
-a----        8/7/2025  4:26 p. m.         270336 eapp3hst.dll
-a----      18/5/2025  10:57 a. m.         217088 eappcfg.dll
-a----       28/2/2025  8:24 a. m.          87552 eappgnui.dll
-a----      13/8/2025  10:55 a. m.         307712 eapphost.dll
-a----       28/2/2025  8:24 a. m.          67584 eappprxy.dll
-a----        8/7/2025  4:26 p. m.          81920 eapprovp.dll
-a----      13/8/2025  10:55 a. m.         224768 eapputil.dll
-a----        8/7/2025  4:26 p. m.         132608 eapsimextdesktop.dll
-a----        8/7/2025  4:26 p. m.         127488 EapTeapConfig.dll
-a----        1/4/2024  3:22 a. m.          85504 EapTeapExt.dll
-a----      13/8/2025  10:55 a. m.         283136 EaseOfAccessDialog.exe
-a----      13/8/2025  10:55 a. m.         147456 easwrt.dll
-a----      13/8/2025  10:55 a. m.       20147712 edgehtml.dll
-a----      13/8/2025  10:55 a. m.         373248 edgeIso.dll
-a----       14/3/2025  7:58 p. m.         728576 EdgeManager.dll
-a----        8/7/2025  4:26 p. m.          92672 EditBufferTestHook.dll
-a----       28/2/2025  8:24 a. m.         219624 EditionUpgradeHelper.dll
-a----      18/5/2025  10:58 a. m.         254176 EditionUpgradeManagerObj.dll
-a----       28/2/2025  8:23 a. m.         117248 edpauditapi.dll
-a----       28/2/2025  8:23 a. m.          56320 edpnotify.exe
-a----       28/2/2025  8:23 a. m.         103424 edputil.dll
-a----       28/2/2025  8:23 a. m.         109056 efsadu.dll
-a----        8/7/2025  4:26 p. m.          74752 efsext.dll
-a----        1/4/2024  3:22 a. m.          12800 efsui.exe
-a----        1/4/2024  3:22 a. m.         107520 efsutil.dll
-a----        8/7/2025  4:26 p. m.         593920 efswrt.dll
-a----       28/2/2025  8:24 a. m.         119296 EhStorAPI.dll
-a----        1/4/2024  3:22 a. m.         121344 EhStorAuthn.exe
-a----        1/4/2024  3:22 a. m.         108032 EhStorPwdMgr.dll
-a----        1/4/2024  3:22 a. m.         185344 els.dll
-a----       28/2/2025  8:24 a. m.          62976 ELSCore.dll
-a----        1/4/2024  3:22 a. m.         122368 elshyph.dll
-a----       14/3/2025  7:58 p. m.         593920 elslad.dll
-a----       28/2/2025  8:24 a. m.          25088 elsTrans.dll
-a----       28/2/2025  8:24 a. m.         758272 EmailApis.dll
-a----        1/4/2024  3:22 a. m.          43520 embeddedmodesvcapi.dll
-a----        1/4/2024  3:22 a. m.          27136 encapi.dll
-a----      18/5/2025  10:57 a. m.          44544 enrollmentapi.dll
-a----        1/4/2024  3:22 a. m.          13312 EnterpriseAppMgmtClient.dll
-a----      18/5/2025  10:57 a. m.          90112 enterpriseresourcemanager.dll
-a----        1/4/2024  3:22 a. m.          72192 eqossnap.dll
-a----        1/4/2024  3:22 a. m.         148992 ErrorDetails.dll
-a----        1/4/2024  3:22 a. m.          41472 ErrorDetailsCore.dll
-a----      18/5/2025  10:57 a. m.         352256 es.dll
-a----      18/5/2025  10:57 a. m.          40448 EsdSip.dll
-a----      18/5/2025  10:57 a. m.        3607552 esent.dll
-a----        1/4/2024  3:22 a. m.          68096 esentprf.dll
-a----      18/5/2025  10:57 a. m.         762368 esentutl.exe
-a----      18/5/2025  10:57 a. m.         623616 esevss.dll
-a----        1/4/2024  3:22 a. m.          30208 esrb.rs
-a----        1/4/2024  3:22 a. m.           2560 ETWCoreUIComponentsResources.dll
-a----        1/4/2024  3:22 a. m.          94208 ETWESEProviderResources.dll
-a----        1/4/2024  3:22 a. m.          41984 EtwRundown.dll
-a----        1/4/2024  3:22 a. m.         314880 eudcedit.exe
-a----        1/4/2024  3:22 a. m.          23552 eventcls.dll
-a----      17/6/2025  10:26 a. m.          34816 eventcreate.exe
-a----        1/4/2024  3:22 a. m.          17363 EventViewer_EventDetails.xsl
-a----       28/2/2025  8:24 a. m.          81408 eventvwr.exe
-a----        1/4/2024  3:22 a. m.         145127 eventvwr.msc
-a----      17/6/2025  10:26 a. m.         577024 evr.dll
-a----      18/5/2025  10:57 a. m.         300680 ExecModelClient.dll
-a----        1/4/2024  3:22 a. m.          29184 execmodelproxy.dll
-a----        1/4/2024  3:22 a. m.          39936 expand.exe
-a----      13/8/2025  10:55 a. m.        2701312 explorer.exe
-a----      13/8/2025  10:55 a. m.        2141696 ExplorerFrame.dll
-a----        1/4/2024  3:22 a. m.         380957 expsrv.dll
-a----       28/2/2025  8:24 a. m.         221184 ExSMime.dll
-a----        1/4/2024  3:22 a. m.          32256 extrac32.exe
-a----       28/2/2025  8:24 a. m.          19456 ExtrasXmlParser.dll
-a----        1/4/2024  3:22 a. m.           8704 f3ahvoas.dll
-a----        1/4/2024  3:22 a. m.          12288 FamilySafetyExt.dll
-a----      13/8/2025  10:55 a. m.         446304 Faultrep.dll
-a----        1/4/2024  3:22 a. m.          23040 fc.exe
-a----      13/8/2025  10:55 a. m.         614400 fcon.dll
-a----      13/8/2025  10:55 a. m.         116224 fdBth.dll
-a----        1/4/2024  3:22 a. m.          10240 fdBthProxy.dll
-a----        1/4/2024  3:22 a. m.          28160 FdDevQuery.dll
-a----       28/2/2025  8:23 a. m.         137728 fde.dll
-a----        1/4/2024  3:22 a. m.         134656 fdeploy.dll
-a----        1/4/2024  3:22 a. m.          49664 fdPnp.dll
-a----       28/2/2025  8:24 a. m.         169472 fdprint.dll
-a----        1/4/2024  3:22 a. m.          23040 fdProxy.dll
-a----      13/8/2025  10:54 a. m.         136192 fdSSDP.dll
-a----        1/4/2024  3:22 a. m.          93184 fdWCN.dll
-a----        1/4/2024  3:22 a. m.          25600 fdWNet.dll
-a----      18/5/2025  10:56 a. m.         131584 fdWSD.dll
-a----        8/7/2025  4:26 p. m.         224256 feclient.dll
-a----       28/2/2025  8:23 a. m.          54784 ffbroker.dll
-a----      13/8/2025  10:55 a. m.         285184 fidocredprov.dll
-a----       28/2/2025  8:24 a. m.         297984 filemgmt.dll
-a----        1/4/2024  3:22 a. m.          15360 find.exe
-a----        1/4/2024  3:22 a. m.          55808 findnetprinters.dll
-a----        1/4/2024  3:22 a. m.          31232 findstr.exe
-a----       28/2/2025  8:24 a. m.          13824 finger.exe
-a----      18/5/2025  10:58 a. m.         112128 fingerprintcredential.dll
-a----      13/8/2025  10:55 a. m.         521728 FirewallAPI.dll
-a----      18/5/2025  10:58 a. m.         305152 FirewallControlPanel.dll
-a----       28/2/2025  8:24 a. m.          19968 fixmapi.exe
-a----      13/8/2025  10:55 a. m.         997360 FlightSettings.dll
-a----        1/4/2024  3:22 a. m.          29528 fltLib.dll
-a----       28/2/2025  8:24 a. m.          26112 fltMC.exe
-a----      18/5/2025  10:57 a. m.         102856 fmifs.dll
-a----        1/4/2024  3:22 a. m.         167936 fms.dll
-a----        1/4/2024  3:22 a. m.         110592 Fondue.exe
-a----      13/8/2025  10:55 a. m.         911360 fontext.dll
-a----      13/8/2025  10:55 a. m.          50688 FontGlyphAnimator.dll
-a----       28/2/2025  8:24 a. m.         103424 fontsub.dll
-a----        1/4/2024  3:22 a. m.         116736 fontview.exe
-a----        1/4/2024  3:22 a. m.          41472 forfiles.exe
-a----        1/4/2024  3:22 a. m.          42496 format.com
-a----        1/4/2024  3:22 a. m.          37888 fpb.rs
-a----        1/4/2024  3:22 a. m.          97280 fphc.dll
-a----        1/4/2024  3:22 a. m.         199168 framedyn.dll
-a----      17/6/2025  10:27 a. m.         240640 framedynos.dll
-a----      13/8/2025  10:55 a. m.         564736 FrameServerClient.dll
-a----      13/8/2025  10:55 a. m.         286720 FrameServerMonitorClient.dll
-a----        1/4/2024  3:22 a. m.          69632 frprov.dll
-a----        1/4/2024  3:22 a. m.         144909 fsmgmt.msc
-a----      17/6/2025  10:26 a. m.         134656 fsquirt.exe
-a----      13/8/2025  10:55 a. m.         458240 fstx.dll
-a----        1/4/2024  3:22 a. m.         203696 fsutil.exe
-a----      13/8/2025  10:55 a. m.          27648 fsutilext.dll
-a----       28/2/2025  8:24 a. m.          54784 ftp.exe
-a----      18/5/2025  10:56 a. m.         153600 fundisc.dll
-a----      13/8/2025  10:55 a. m.        1071616 fveapi.dll
-a----      13/8/2025  10:55 a. m.         617472 fveapibase.dll
-a----       28/2/2025  8:24 a. m.          33792 fvecerts.dll
-a----      18/5/2025  10:58 a. m.         230912 fwbase.dll
-a----       28/2/2025  8:24 a. m.          55296 fwcfg.dll
-a----      13/8/2025  10:55 a. m.         333824 fwpolicyiomgr.dll
-a----      13/8/2025  10:55 a. m.         383488 FWPUCLNT.DLL
-a----      18/5/2025  10:57 a. m.         253952 FXSAPI.dll
-a----      18/5/2025  10:57 a. m.         108544 FXSCOM.dll
-a----      18/5/2025  10:57 a. m.         550912 FXSCOMEX.dll
-a----      18/5/2025  10:57 a. m.          65536 FXSEXT32.dll
-a----       28/2/2025  8:24 a. m.         925696 FXSRESM.dll
-a----      18/5/2025  10:57 a. m.         135168 FXSXP32.dll
-a----       28/2/2025  8:24 a. m.          52736 g711codc.ax
-a----       28/2/2025  8:24 a. m.         249856 GameBarPresenceWriter.exe
-a----       28/2/2025  8:24 a. m.          17408 GameBarPresenceWriter.proxy.dll
-a----        1/4/2024  3:22 a. m.          12800 GameChatOverlayExt.dll
-a----       14/3/2025  7:58 p. m.         110592 GameChatTranscription.dll
-a----      13/8/2025  10:55 a. m.         275800 GameInput.dll
-a----      13/8/2025  10:55 a. m.          83456 gamemode.dll
-a----      18/5/2025  10:58 a. m.         967168 GamePanel.exe
-a----       28/2/2025  8:24 a. m.          18944 GamePanelExternalHook.dll
-a----        1/4/2024  3:22 a. m.          20480 gameux.dll
-a----        1/4/2024  3:22 a. m.         123392 gamingtcui.dll
-a----        1/4/2024  3:22 a. m.          24006 gb2312.uce
-a----       28/2/2025  8:24 a. m.         125440 gcdef.dll
-a----      13/8/2025  10:55 a. m.         136952 gdi32.dll
-a----      13/8/2025  10:55 a. m.         982440 gdi32full.dll
-a----      13/8/2025  10:55 a. m.        1551872 GdiPlus.dll
-a----      17/6/2025  10:26 a. m.         115712 genpix.dll
-a----       28/2/2025  8:24 a. m.          64000 Geocommon.dll
-a----      13/8/2025  10:55 a. m.         390656 Geolocation.dll
-a----        1/4/2024  3:22 a. m.          67072 getmac.exe
-a----        1/4/2024  3:22 a. m.           9216 getuname.dll
-a----        1/4/2024  3:22 a. m.         406016 glmf32.dll
-a----      13/8/2025  10:55 a. m.         156160 globinputhost.dll
-a----        1/4/2024  3:22 a. m.         254976 glu32.dll
-a----      18/5/2025  10:58 a. m.          74240 gmsaclient.dll
-a----       31/3/2024  3:23 p. m.         276800 gnsdk_fp.dll
-a----       28/2/2025  8:24 a. m.         120832 gpapi.dll
-a----      13/8/2025  10:55 a. m.         588800 gpedit.dll
-a----       1/4/2024  12:30 p. m.         147439 gpedit.msc
-a----      13/8/2025  10:55 a. m.         668672 gpprefcl.dll
-a----       28/2/2025  8:24 a. m.          32768 gpprnext.dll
-a----      13/8/2025  10:55 a. m.         277504 gpresult.exe
-a----       1/4/2024  12:30 p. m.          44544 gpscript.dll
-a----       1/4/2024  12:30 p. m.          40960 gpscript.exe
-a----        1/4/2024  3:22 a. m.          21504 gptext.dll
-a----       14/3/2025  7:58 p. m.          26624 gpupdate.exe
-a----      13/8/2025  10:55 a. m.         213504 GraphicsCapture.dll
-a----        1/4/2024  3:22 a. m.          17920 grb.rs
-a----        1/4/2024  3:22 a. m.          17920 grpconv.exe
-a----        1/4/2024  3:22 a. m.          68096 hbaapi.dll
-a----        1/4/2024  3:22 a. m.          50688 hcproviders.dll
-a----        1/4/2024  3:22 a. m.          47992 HdcpHandler.dll
-a----        1/4/2024  3:22 a. m.         374272 hdwwiz.cpl
-a----        1/4/2024  3:22 a. m.          59904 hdwwiz.exe
-a----      17/6/2025  10:26 a. m.         296448 HeatCore.dll
-a----        1/4/2024  3:22 a. m.          10240 help.exe
-a----        1/4/2024  3:22 a. m.          55296 HelpPaneProxy.dll
-a----      18/5/2025  10:57 a. m.         166400 hgcpl.dll
-a----       14/3/2025  7:58 p. m.          16896 hh.exe
-a----      13/8/2025  10:55 a. m.         655360 hhctrl.ocx
-a----       14/3/2025  7:58 p. m.          46080 hhsetup.dll
-a----        1/4/2024  3:22 a. m.          27648 hid.dll
-a----        1/4/2024  3:22 a. m.          32768 hidphone.tsp
-a----        8/7/2025  4:26 p. m.          41472 hidserv.dll
-a----      18/5/2025  10:57 a. m.         129536 hlink.dll
-a----      18/5/2025  10:58 a. m.          70144 hmkd.dll
-a----       14/3/2025  7:58 p. m.         422040 hnetcfg.dll
-a----       14/3/2025  7:58 p. m.         230464 HNetCfgClient.dll
-a----        1/4/2024  3:22 a. m.          48640 hnetmon.dll
-a----       28/2/2025  8:24 a. m.          12288 HOSTNAME.EXE
-a----      17/6/2025  10:26 a. m.         110080 HrtfApo.dll
-a----       28/2/2025  8:24 a. m.        2381672 HrtfDspCpu.dll
-a----       28/2/2025  8:24 a. m.         342528 html.iec
-a----      13/8/2025  10:55 a. m.          59976 httpapi.dll
-a----       28/2/2025  8:24 a. m.          36352 htui.dll
-a----      18/5/2025  10:57 a. m.          97224 HvsiManagementApi.dll
-a----        1/4/2024  3:22 a. m.          22016 IA2ComProxy.dll
-a----        1/4/2024  3:22 a. m.         197632 iac25_32.ax
-a----       28/2/2025  8:24 a. m.          31232 ias.dll
-a----       28/2/2025  8:24 a. m.          75776 iasacct.dll
-a----        1/4/2024  3:22 a. m.          61952 iasads.dll
-a----        1/4/2024  3:22 a. m.          64512 iasdatastore.dll
-a----       28/2/2025  8:24 a. m.          84992 iashlpr.dll
-a----        1/4/2024  3:22 a. m.         606000 IasMigPlugin.dll
-a----       28/2/2025  8:24 a. m.         113664 iasnap.dll
-a----       28/2/2025  8:24 a. m.          50688 iaspolcy.dll
-a----       28/2/2025  8:24 a. m.         206848 iasrad.dll
-a----        1/4/2024  3:22 a. m.         140800 iasrecst.dll
-a----       28/2/2025  8:24 a. m.         212992 iassam.dll
-a----        1/4/2024  3:22 a. m.         361984 iassdo.dll
-a----       28/2/2025  8:24 a. m.         154112 iassvcs.dll
-a----       28/2/2025  8:24 a. m.          30720 icacls.exe
-a----        1/4/2024  3:22 a. m.          90624 iccvid.dll
-a----       28/2/2025  8:24 a. m.         232448 icm32.dll
-a----        1/4/2024  3:22 a. m.           2560 icmp.dll
-a----       28/2/2025  8:24 a. m.          22016 icmui.dll
-a----        1/4/2024  3:22 a. m.          12800 IconCodecService.dll
-a----       28/2/2025  8:24 a. m.          79360 icsigd.dll
-a----       28/2/2025  8:24 a. m.          23848 icsunattend.exe
-ar---      18/5/2025  10:57 a. m.        2183816 icu.dll
-ar---       28/2/2025  8:24 a. m.          24576 icuin.dll
-ar---       28/2/2025  8:24 a. m.          29184 icuuc.dll
-a----      18/5/2025  10:57 a. m.         114176 IdCtrls.dll
-a----        1/4/2024  3:22 a. m.          60458 ideograf.uce
-a----        1/4/2024  3:22 a. m.         128512 IDStore.dll
-a----       28/2/2025  8:24 a. m.         124416 IEAdvpack.dll
-a----       28/2/2025  8:24 a. m.         756736 ieapfltr.dll
-a----       28/2/2025  8:24 a. m.         350208 iedkcs32.dll
-a----      13/8/2025  10:55 a. m.        6657536 ieframe.dll
-a----      17/6/2025  10:26 a. m.          65536 iemigplugin.dll
-a----       28/2/2025  8:24 a. m.         128512 iepeers.dll
-a----      18/5/2025  10:57 a. m.         289792 ieproxy.dll
-a----        1/4/2024  3:22 a. m.          37888 IEProxyDesktop.dll
-a----       28/2/2025  8:24 a. m.          41472 iernonce.dll
-a----      13/8/2025  10:55 a. m.        2374408 iertutil.dll
-a----       28/2/2025  8:24 a. m.          72704 iesetup.dll
-a----        1/4/2024  3:22 a. m.          40448 iesysprep.dll
-a----      13/8/2025  10:55 a. m.         542208 ieui.dll
-a----        1/4/2024  3:22 a. m.           3329 ieuinit.inf
-a----        1/4/2024  3:22 a. m.          63488 ieUnatt.exe
-a----      13/8/2025  10:55 a. m.         158720 iexpress.exe
-a----        1/4/2024  3:22 a. m.          27648 ifmon.dll
-a----        1/4/2024  3:22 a. m.         198960 ifsutil.dll
-a----        1/4/2024  3:22 a. m.          14848 ifsutilx.dll
-a----        1/4/2024  3:22 a. m.          34720 imaadp32.acm
-a----      17/6/2025  10:26 a. m.         102864 imagehlp.dll
-a----        8/7/2025  4:26 p. m.           2560 imageres.dll
-a----        1/4/2024  3:22 a. m.           2560 imagesp1.dll
-a----        1/4/2024  3:22 a. m.         118784 imapi.dll
-a----        1/4/2024  3:22 a. m.         429056 imapi2.dll
-a----        1/4/2024  3:22 a. m.         781824 imapi2fs.dll
-a----      18/5/2025  10:57 a. m.          87040 ime_textinputhelpers.dll
-a----       28/2/2025  8:24 a. m.          46080 imgutil.dll
-a----        8/7/2025  4:26 p. m.         145200 imm32.dll
-a----        8/7/2025  4:26 p. m.         205824 IndexedDbLegacy.dll
-a----      13/8/2025  10:55 a. m.         954880 inetcomm.dll
-a----      13/8/2025  10:55 a. m.         482816 inetcpl.cpl
-a----        1/4/2024  3:22 a. m.          54272 inetmib1.dll
-a----       28/2/2025  8:24 a. m.          84992 INETRES.dll
-a----        1/4/2024  3:22 a. m.          12800 InfDefaultInstall.exe
-a----       28/2/2025  8:24 a. m.         229888 InkEd.dll
-a----      17/6/2025  10:27 a. m.         726016 InkObjCore.dll
-a----      13/8/2025  10:55 a. m.         356240 input.dll
-a----      13/8/2025  10:55 a. m.        1514920 InputHost.dll
-a----      13/8/2025  10:55 a. m.         134144 InputInjectionBroker.dll
-a----      13/8/2025  10:55 a. m.         702976 InputSwitch.dll
-a----      17/6/2025  10:26 a. m.          99840 InputSwitchToastHandler.exe
-a----        1/4/2024  3:22 a. m.         101376 inseng.dll
-a----      13/8/2025  10:55 a. m.        2309120 InstallService.dll
-a----      13/8/2025  10:55 a. m.         358400 InstallServiceTasks.dll
-a----      17/6/2025  10:27 a. m.           9216 instnm.exe
-a----      13/8/2025  10:55 a. m.          34314 IntegratedServicesRegionPolicySet.json
-a----        1/4/2024  6:57 p. m.         573640 IntelControlLib32.dll
-a----        1/4/2024  6:57 p. m.         480832 intel_gfx_api-x86.dll
-a----      18/5/2025  10:57 a. m.         186880 intl.cpl
-a----      17/6/2025  10:26 a. m.           2560 iologmsg.dll
-a----      13/8/2025  10:55 a. m.          33792 ipconfig.exe
-a----      13/8/2025  10:55 a. m.         147808 IPHLPAPI.DLL
-a----        1/4/2024  3:22 a. m.          36624 IpNatHlpClient.dll
-a----       28/2/2025  8:24 a. m.           2560 iprop.dll
-a----        8/7/2025  4:26 p. m.           9728 iprtprio.dll
-a----        8/7/2025  4:26 p. m.         528384 iprtrmgr.dll
-a----        1/4/2024  3:22 a. m.         335872 ipsecsnp.dll
-a----       28/2/2025  8:24 a. m.         460800 ipsmsnap.dll
-a----        1/4/2024  3:22 a. m.          11264 ir32_32.dll
-a----        1/4/2024  3:22 a. m.         197632 ir32_32original.dll
-a----        1/4/2024  3:22 a. m.          11776 ir41_32.ax
-a----        1/4/2024  3:22 a. m.         839680 ir41_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qc.dll
-a----        1/4/2024  3:22 a. m.         120320 ir41_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qcx.dll
-a----        1/4/2024  3:22 a. m.         338432 ir41_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          11776 ir50_32.dll
-a----        1/4/2024  3:22 a. m.         746496 ir50_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qc.dll
-a----        1/4/2024  3:22 a. m.         200192 ir50_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qcx.dll
-a----        1/4/2024  3:22 a. m.         183808 ir50_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          42944 iri.dll
-a----        1/4/2024  3:22 a. m.          29184 irprops.cpl
-a----       28/2/2025  8:24 a. m.          44544 iscsicli.exe
-a----       28/2/2025  8:24 a. m.          88064 iscsicpl.dll
-a----       28/2/2025  8:24 a. m.          10752 iscsicpl.exe
-a----       28/2/2025  8:24 a. m.          56320 iscsidsc.dll
-a----       28/2/2025  8:24 a. m.          10240 iscsied.dll
-a----       28/2/2025  8:24 a. m.          29696 iscsium.dll
-a----       28/2/2025  8:24 a. m.          69120 iscsiwmi.dll
-a----       28/2/2025  8:24 a. m.          98304 iscsiwmiv2.dll
-a----       28/2/2025  8:24 a. m.         112640 isoburn.exe
-a----       28/2/2025  8:24 a. m.         162304 itircl.dll
-a----      13/8/2025  10:55 a. m.         206848 itss.dll
-a----        1/4/2024  3:22 a. m.         146944 ivfsrc.ax
-a----        1/4/2024  3:22 a. m.          51712 iyuv_32.dll
-a----        1/4/2024  3:22 a. m.          19456 JavaScriptCollectionAgent.dll
-a----        1/4/2024  2:21 a. m.         273936 JHI.dll
-a----        1/4/2024  3:22 a. m.          51200 joinproviderol.dll
-a----      18/5/2025  10:57 a. m.         165376 joinutil.dll
-a----        1/4/2024  3:22 a. m.          92160 joy.cpl
-a----       28/2/2025  8:24 a. m.         518144 JpMapControl.dll
-a----      13/8/2025  10:55 a. m.         862208 jscript.dll
-a----      13/8/2025  10:55 a. m.        3860480 jscript9.dll
-a----      18/5/2025  10:58 a. m.         589824 jscript9diag.dll
-a----      13/8/2025  10:55 a. m.        4217856 jscript9Legacy.dll
-a----        8/7/2025  4:26 p. m.          15032 jsproxy.dll
-a----        1/4/2024  3:22 a. m.           6948 kanji_1.uce
-a----        1/4/2024  3:22 a. m.           8484 kanji_2.uce
-a----       28/2/2025  8:24 a. m.           7680 kbd101.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101a.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101b.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbd101c.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd103.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbd106.dll
-a----       28/2/2025  8:24 a. m.           7680 kbd106n.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDA1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDA2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDA3.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDADLM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDAL.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDARME.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdarmph.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdarmty.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDARMW.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdax2.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDAZE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZEL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBASH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBENE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBLR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBUG.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBULG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCA.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDCAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCHER.DLL
-a----       28/2/2025  8:24 a. m.          16896 KBDCHERP.DLL
-a----       28/2/2025  8:24 a. m.          10752 KBDCMK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCR.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV2.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDDV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDDZO.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDES.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDEST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDFA.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdfar.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDFC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFI.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDFI1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFR.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNA.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFTHRK.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGAE.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDGEO.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdgeoer.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeome.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdgeooa.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeoqw.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDGKL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGR1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDGRLND.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGTHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHAU.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHAW.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE220.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE319.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDHEB.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdhebl3.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdhebsi.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA3.DLL
-a----       28/2/2025  8:24 a. m.           9728 KBDHEPT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHU1.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdibm02.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDIBO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINASA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINBEN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINDEV.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDINEN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINGUJ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINHIN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINKAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINMAL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINMAR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINPUN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINTAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINTEL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDINUK2.DLL
-a----      18/5/2025  10:57 a. m.           8704 KBDINUK3.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIR.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIT142.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDIULAT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDJAV.DLL
-a----      17/6/2025  10:26 a. m.          14336 KBDJPN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKAZ.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDKHMR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKNI.DLL
-a----      17/6/2025  10:26 a. m.          13824 KBDKOR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKURD.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDKYR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLAO.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdlisub.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdlisus.dll
-a----       28/2/2025  8:24 a. m.           8192 kbdlk41a.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDLT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLV1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDLVST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMACST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMLT47.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMLT48.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMON.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONMO.DLL
-a----      18/5/2025  10:57 a. m.           7168 KBDMONS2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONST.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMYAN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNE.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec95.DLL
-a----       28/2/2025  8:24 a. m.          10240 kbdnecat.DLL
-a----       28/2/2025  8:24 a. m.           8704 kbdnecnt.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDNEPR.DLL
-a----       28/2/2025  8:24 a. m.           6656 kbdnko.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDNO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNO1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNSO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNTL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOGHAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLCH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDPASH.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdphags.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDPL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPL1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDRO.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROPR.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDRU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDRU1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDRUM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSL1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSFI.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSNO.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDSN1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSORA.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSOREX.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSORS1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSORST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSP.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSW.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSW09.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAILE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAJIK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTAT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH0.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH3.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRC.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRD.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTT102.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUQ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTURME.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTZM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDUKX.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDUR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUR1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDURDU.DLL
-a----      17/6/2025  10:26 a. m.           8192 KBDUS.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUSX.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUZB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDVNTC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDWOL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDYAK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYBA.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYCC.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDYCL.DLL
-a----      13/8/2025  10:55 a. m.         145168 kerb3961.dll
-a----      13/8/2025  10:55 a. m.         165376 KerbClientShared.dll
-a----      13/8/2025  10:55 a. m.        1042432 kerberos.dll
-a----      13/8/2025  10:55 a. m.          74968 kernel.appcore.dll
-a----      13/8/2025  10:55 a. m.         683216 kernel32.dll
-a----      13/8/2025  10:55 a. m.        2917264 KernelBase.dll
-a----       1/4/2024  12:30 p. m.          36272 KeyboardFilterCore.dll
-a----       1/4/2024  12:30 p. m.          51632 KeyboardFilterShim.dll
-a----       28/2/2025  8:24 a. m.          60416 KeyCredMgr.dll
-a----       28/2/2025  8:24 a. m.          69632 keyiso.dll
-a----        1/4/2024  3:22 a. m.          47104 keymgr.dll
-a----        1/4/2024  3:22 a. m.          39424 kmddsp.tsp
-a----        1/4/2024  3:22 a. m.          12876 korean.uce
-a----       28/2/2025  8:24 a. m.         276912 ksproxy.ax
-a----       28/2/2025  8:24 a. m.         104392 kstvtune.ax
-a----        1/4/2024  3:22 a. m.          23712 ksuser.dll
-a----       28/2/2025  8:24 a. m.         126896 Kswdmcap.ax
-a----        1/4/2024  3:22 a. m.          67488 ksxbar.ax
-a----        1/4/2024  3:22 a. m.          15872 ktmutil.exe
-a----        1/4/2024  3:22 a. m.          21504 ktmw32.dll
-a----        1/4/2024  3:22 a. m.          64000 l2gpstore.dll
-a----        1/4/2024  3:22 a. m.          62976 l2nacp.dll
-a----       1/4/2024  12:30 p. m.          74752 l3codeca.acm
-a----       1/4/2024  12:30 p. m.         196096 l3codecp.acm
-a----        1/4/2024  3:22 a. m.          15872 label.exe
-a----        8/7/2025  4:26 p. m.         144896 LampArray.dll
-a----      18/5/2025  10:57 a. m.         205112 LanguageOverlayUtil.dll
-a----       1/4/2024  12:30 p. m.           9216 LAPRXY.DLL
-a----      18/5/2025  10:57 a. m.          10752 LaunchTM.exe
-a----        8/7/2025  4:26 p. m.          54272 LaunchWinApp.exe
-a----        1/4/2024  3:22 a. m.         211938 lcphrase.tbl
-a----        1/4/2024  3:22 a. m.          24114 lcptr.tbl
-a----        1/4/2024  6:58 p. m.         738000 libmfxhw32.dll
-a----      20/10/2024  3:58 p. m.        1321016 libomp140.i386.dll
-a----      20/10/2024  3:58 p. m.        1320992 libomp140d.i386.dll
-a----        1/4/2024  6:58 p. m.         668584 libvpl.dll
-a----      13/8/2025  10:55 a. m.         951208 LicenseManager.dll
-a----       28/2/2025  8:24 a. m.          94720 LicenseManagerApi.dll
-a----      18/5/2025  10:58 a. m.         505344 LicensingDiagSpp.dll
-a----      13/8/2025  10:55 a. m.         701840 LicensingWinRT.dll
-a----        1/4/2024  3:22 a. m.          26624 licmgr10.dll
-a----        1/4/2024  3:22 a. m.          25600 linkinfo.dll
-a----       28/2/2025  8:23 a. m.          87552 loadperf.dll
-a----      18/5/2025  10:57 a. m.         861992 locale.nls
-a----       14/3/2025  7:57 p. m.         480768 localsec.dll
-a----        8/7/2025  4:26 p. m.         333312 LocationApi.dll
-a----       28/2/2025  8:24 a. m.          37888 LocationFrameworkInternalPS.dll
-a----       28/2/2025  8:24 a. m.          27456 LocationFrameworkPS.dll
-a----      17/6/2025  10:26 a. m.         332800 LockAppBroker.dll
-a----      17/6/2025  10:26 a. m.         307712 LockScreenData.dll
-a----       28/2/2025  8:24 a. m.          67584 lodctr.exe
-a----       1/4/2024  12:30 p. m.          90112 logagent.exe
-a----       28/2/2025  8:24 a. m.          66560 loghours.dll
-a----        1/4/2024  3:22 a. m.          86016 logman.exe
-a----      17/6/2025  10:27 a. m.         208184 logoncli.dll
-a----       28/2/2025  8:24 a. m.           2560 lpk.dll
-a----      13/8/2025  10:55 a. m.          25088 lsmproxy.dll
-a----      13/8/2025  10:55 a. m.          71680 luiapi.dll
-a----        1/4/2024  3:22 a. m.         144998 lusrmgr.msc
-a----        1/4/2024  3:22 a. m.          40448 lxutil.dll
-a----        1/4/2024  3:22 a. m.           2560 lz32.dll
-a----        1/4/2024  3:22 a. m.           9926 l_intl.nls
-a----        1/4/2024  3:22 a. m.          44544 Magnification.dll
-a----      13/8/2025  10:55 a. m.         751104 Magnify.exe
-a----       28/2/2025  8:24 a. m.          60928 main.cpl
-a----        1/4/2024  3:22 a. m.          69632 makecab.exe
-a----       28/2/2025  8:24 a. m.         441344 MapConfiguration.dll
-a----       28/2/2025  8:24 a. m.         181248 MapControlCore.dll
-a----       28/2/2025  8:24 a. m.           2560 MapControlStringsRes.dll
-a----       28/2/2025  8:24 a. m.        1912320 MapGeocoder.dll
-a----        8/7/2025  4:26 p. m.         138752 mapi32.dll
-a----        8/7/2025  4:26 p. m.         138752 mapistub.dll
-a----      13/8/2025  10:55 a. m.        2424320 MapRouter.dll
-a----       28/2/2025  8:24 a. m.          99328 MapsBtSvc.dll
-a----       28/2/2025  8:24 a. m.         160688 mavinject.exe
-a----      13/8/2025  10:55 a. m.         508928 MbaeApi.dll
-a----        8/7/2025  4:26 p. m.         921600 MbaeApiPublic.dll
-a----      18/5/2025  10:58 a. m.         477696 mbsmsapi.dll
-a----        1/4/2024  3:22 a. m.          71168 mbussdapi.dll
-a----      18/5/2025  10:58 a. m.          96768 mcbuilder.exe
-a----      31/3/2024  12:45 p. m.         147456 MCCSEngineShared.dll
-a----       28/2/2025  8:24 a. m.          86016 mciavi32.dll
-a----        1/4/2024  3:22 a. m.          41984 mcicda.dll
-a----        1/4/2024  3:22 a. m.          41984 mciqtz32.dll
-a----        1/4/2024  3:22 a. m.          25088 mciseq.dll
-a----        1/4/2024  3:22 a. m.          25600 mciwave.dll
-a----       28/2/2025  8:24 a. m.         923648 MCRecvSrc.dll
-a----        1/4/2024  3:22 a. m.          62464 mdminst.dll
-a----       14/3/2025  7:57 p. m.          34304 mdmlocalmanagement.dll
-a----      13/8/2025  10:55 a. m.         446464 mdmregistration.dll
-a----      17/6/2025  10:26 a. m.         857088 MessagingDataModel2.dll
-a----       16/9/2025  5:21 p. m.             71 MeWMIProv.log
-a----      13/8/2025  10:55 a. m.         499464 mf.dll
-a----      18/5/2025  10:57 a. m.          80896 mf3216.dll
-a----      18/5/2025  10:58 a. m.        1437464 mfAACEnc.dll
-a----      13/8/2025  10:55 a. m.        1316080 mfasfsrcsnk.dll
-a----        8/7/2025  4:26 p. m.         905992 mfaudiocnv.dll
-a----       11/6/2025  5:25 a. m.        4853888 mfc140.dll
-a----       11/6/2025  5:25 a. m.          51360 mfc140chs.dll
-a----       11/6/2025  5:25 a. m.          51280 mfc140cht.dll
-a----      20/10/2024  3:58 p. m.        9073208 mfc140d.dll
-a----       11/6/2025  5:25 a. m.          79984 mfc140deu.dll
-a----       11/6/2025  5:25 a. m.          70280 mfc140enu.dll
-a----       11/6/2025  5:25 a. m.          78976 mfc140esn.dll
-a----       11/6/2025  5:25 a. m.          79976 mfc140fra.dll
-a----       11/6/2025  5:25 a. m.          77936 mfc140ita.dll
-a----       11/6/2025  5:25 a. m.          59008 mfc140jpn.dll
-a----       11/6/2025  5:25 a. m.          58496 mfc140kor.dll
-a----       11/6/2025  5:25 a. m.          75912 mfc140rus.dll
-a----       11/6/2025  5:25 a. m.        4880464 mfc140u.dll
-a----      20/10/2024  3:58 p. m.        9145912 mfc140ud.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40u.dll
-a----      17/6/2025  10:26 a. m.        1265664 mfc42.dll
-a----      17/6/2025  10:26 a. m.        1185280 mfc42u.dll
-a----      13/8/2025  10:55 a. m.         678696 MFCaptureEngine.dll
-a----       11/6/2025  5:25 a. m.          87152 mfcm140.dll
-a----      20/10/2024  3:58 p. m.          99384 mfcm140d.dll
-a----       11/6/2025  5:25 a. m.          87120 mfcm140u.dll
-a----      20/10/2024  3:58 p. m.          98888 mfcm140ud.dll
-a----      13/8/2025  10:55 a. m.        3785512 mfcore.dll
-a----        1/4/2024  3:22 a. m.          29696 mfcsubs.dll
-a----      17/6/2025  10:26 a. m.         788288 mfds.dll
-a----      17/6/2025  10:26 a. m.         220672 MFDshowReverseBridge.dll
-a----       28/2/2025  8:24 a. m.         176640 mfdvdec.dll
-a----      18/5/2025  10:58 a. m.          70656 mferror.dll
-a----      18/5/2025  10:58 a. m.          46592 mfh263enc.dll
-a----        8/7/2025  4:26 p. m.         557568 mfh264enc.dll
-a----      13/8/2025  10:55 a. m.         209920 mfksproxy.dll
-a----      13/8/2025  10:55 a. m.        3811328 MFMediaEngine.dll
-a----      13/8/2025  10:55 a. m.         367616 mfmjpegdec.dll
-a----      13/8/2025  10:55 a. m.         884736 mfmkvsrcsnk.dll
-a----      17/6/2025  10:26 a. m.        1975168 mfmp4srcsnk.dll
-a----      13/8/2025  10:55 a. m.         999976 mfmpeg2srcsnk.dll
-a----       28/2/2025  8:24 a. m.         935456 mfnetcore.dll
-a----       28/2/2025  8:24 a. m.        1278288 mfnetsrc.dll
-a----       1/4/2024  12:30 p. m.        1087680 mfperfhelper.dll
-a----      13/8/2025  10:55 a. m.        1744808 mfplat.dll
-a----      13/8/2025  10:55 a. m.         523800 MFPlay.dll
-a----       28/2/2025  8:24 a. m.          44520 mfpmp.exe
-a----       28/2/2025  8:24 a. m.         113200 mfps.dll
-a----      13/8/2025  10:55 a. m.         769616 mfreadwrite.dll
-a----      13/8/2025  10:55 a. m.         549048 mfsensorgroup.dll
-a----      17/6/2025  10:26 a. m.        1451408 mfsrcsnk.dll
-a----      13/8/2025  10:55 a. m.        1369272 mfsvr.dll
-a----       1/4/2024  12:30 p. m.         352176 mftranscode.dll
-a----       1/4/2024  12:30 p. m.          87176 mfvdsp.dll
-a----       1/4/2024  12:30 p. m.          40960 mfvfw.dll
-a----       28/2/2025  8:24 a. m.         243712 MFWMAAEC.DLL
-a----        1/4/2024  6:55 p. m.       20707960 mfxplugin32_hw.dll
-a----        1/4/2024  3:22 a. m.          19456 mgmtapi.dll
-a----        1/4/2024  3:22 a. m.         103936 mi.dll
-a----        1/4/2024  3:22 a. m.          74240 mibincodec.dll
-a----      13/8/2025  10:54 a. m.         163840 Microsoft.Bluetooth.Proxy.dll
-a----      13/8/2025  10:55 a. m.         600064 Microsoft.Internal.FrameworkUdk.System.dll
-a----        1/4/2024  3:22 a. m.          74392 Microsoft.Internal.WarpPal.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Management.Infrastructure.Native.Unmanaged.dll
-a----      13/8/2025  10:55 a. m.        1513856 Microsoft.Uev.AppAgent.dll
-a----       28/2/2025  8:24 a. m.          51200 Microsoft.Uev.Office2010CustomActions.dll
-a----      13/8/2025  10:55 a. m.         399360 Microsoft.Uev.Office2013CustomActions.dll
-a----        1/4/2024  3:22 a. m.          15360 Microsoft.Windows.Storage.Core.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Windows.Storage.StorageBusCache.dll
-a----        8/7/2025  4:27 p. m.         240640 MicrosoftAccountTokenProvider.dll
-a----      13/8/2025  10:55 a. m.         469504 MicrosoftAccountWAMExtension.dll
-a----       28/2/2025  8:23 a. m.          21504 midimap.dll
-a----        1/4/2024  3:22 a. m.         102832 migisol.dll
-a----       28/2/2025  8:24 a. m.         183296 miguiresource.dll
-a----        1/4/2024  3:22 a. m.          62464 mimefilt.dll
-a----        1/4/2024  3:22 a. m.         120832 mimofcodec.dll
-a----        1/4/2024  3:22 a. m.          18944 MinstoreEvents.dll
-a----      18/5/2025  10:58 a. m.         913920 MiracastReceiver.dll
-a----      18/5/2025  10:58 a. m.          76288 MiracastReceiverExt.dll
-a----        1/4/2024  3:22 a. m.          33792 MirrorDrvCompat.dll
-a----      13/8/2025  10:55 a. m.        2972064 mispace.dll
-a----        1/4/2024  3:22 a. m.          78336 MitigationConfiguration.dll
-a----       14/3/2025  7:58 p. m.         188416 miutils.dll
-a----        1/4/2024  3:22 a. m.         673088 mlang.dat
-a----        1/4/2024  3:22 a. m.         203264 mlang.dll
-a----      13/8/2025  10:55 a. m.        1542656 mmc.exe
-a----        1/4/2024  3:24 a. m.           3103 mmc.exe.config
-a----        8/7/2025  4:26 p. m.         154624 mmcbase.dll
-a----      13/8/2025  10:55 a. m.        1789440 mmcndmgr.dll
-a----        8/7/2025  4:26 p. m.         120832 mmcshext.dll
-a----      13/8/2025  10:55 a. m.         527920 MMDevAPI.dll
-a----       28/2/2025  8:24 a. m.        1390080 mmgaclient.dll
-a----        1/4/2024  3:22 a. m.          52736 mmgaproxystub.dll
-a----       28/2/2025  8:24 a. m.        1065984 mmgaserver.exe
-a----        1/4/2024  3:22 a. m.           3584 mmres.dll
-a----      18/5/2025  10:58 a. m.         301568 mmsys.cpl
-a----      18/5/2025  10:57 a. m.          82944 mobilenetworking.dll
-a----        1/4/2024  3:22 a. m.          97280 mobsync.exe
-a----        1/4/2024  3:22 a. m.          27648 mode.com
-a----       28/2/2025  8:24 a. m.         171520 modemui.dll
-a----        1/4/2024  3:22 a. m.          25088 more.com
-a----        1/4/2024  3:22 a. m.           2560 moricons.dll
-a----       28/2/2025  8:24 a. m.          88576 MosHostClient.dll
-a----      17/6/2025  10:26 a. m.          91136 MosStorage.dll
-a----        1/4/2024  3:22 a. m.          15872 mountvol.exe
-a----      17/6/2025  10:26 a. m.          96648 MP3DMOD.DLL
-a----       1/4/2024  12:30 p. m.         272128 MP43DECD.DLL
-a----        8/7/2025  4:26 p. m.         352288 MP4SDECD.DLL
-a----      17/6/2025  10:27 a. m.          80816 Mpeg2Data.ax
-a----       28/2/2025  8:24 a. m.          79304 MpeHttpExt.dll
-a----       28/2/2025  8:24 a. m.         229808 mpg2splt.ax
-a----       28/2/2025  8:24 a. m.         273288 MPG4DECD.DLL
-a----       28/2/2025  8:24 a. m.          95136 mpr.dll
-a----      13/8/2025  10:55 a. m.         458752 mprapi.dll
-a----        8/7/2025  4:26 p. m.         748544 mprddm.dll
-a----        8/7/2025  4:26 p. m.         411648 mprdim.dll
-a----        1/4/2024  3:22 a. m.          13312 mprext.dll
-a----       28/2/2025  8:24 a. m.         115712 mprmsg.dll
-a----       28/2/2025  8:24 a. m.          14848 MRINFO.EXE
-a----      13/8/2025  10:55 a. m.         921504 MrmCoreR.dll
-a----      13/8/2025  10:55 a. m.         330112 MrmDeploy.dll
-a----      13/8/2025  10:55 a. m.         651776 MrmIndexer.dll
-a----        1/4/2024  3:22 a. m.          15360 mrt100.dll
-a----        1/4/2024  3:22 a. m.          16896 mrt_map.dll
-a----        1/4/2024  3:22 a. m.          50688 ms3dthumbnailprovider.dll
-a----      18/5/2025  10:58 a. m.         121344 msaatext.dll
-a----      17/6/2025  10:26 a. m.         204800 MSAC3ENC.DLL
-a----       28/2/2025  8:23 a. m.          97704 msacm32.dll
-a----       28/2/2025  8:24 a. m.          28160 msacm32.drv
-a----        1/4/2024  3:22 a. m.          34048 msadp32.acm
-a----        1/4/2024  3:22 a. m.           2560 msafd.dll
-a----       1/4/2024  12:30 p. m.          51200 MSAlacDecoder.dll
-a----       1/4/2024  12:30 p. m.          57344 MSAlacEncoder.dll
-a----       1/4/2024  12:30 p. m.         136704 MSAMRNBDecoder.dll
-a----       1/4/2024  12:30 p. m.         215040 MSAMRNBEncoder.dll
-a----       1/4/2024  12:30 p. m.          26112 MSAMRNBSink.dll
-a----       1/4/2024  12:30 p. m.          99840 MSAMRNBSource.dll
-a----      13/8/2025  10:55 a. m.          52256 msasn1.dll
-a----      13/8/2025  10:55 a. m.         866192 MSAudDecMFT.dll
-a----        8/7/2025  4:26 p. m.         155648 msaudite.dll
-a----        1/4/2024  3:22 a. m.          34816 msauserext.dll
-a----      18/5/2025  10:58 a. m.         273920 mscandui.dll
-a----        1/4/2024  3:22 a. m.          12288 mscat32.dll
-a----       28/2/2025  8:25 a. m.         235520 msclmd.dll
-a----      13/8/2025  10:55 a. m.         680824 mscms.dll
-a----      18/5/2025  10:58 a. m.         327168 mscoree.dll
-a----        1/4/2024  3:22 a. m.          19968 mscorier.dll
-a----        1/4/2024  3:22 a. m.          83848 mscories.dll
-a----        1/4/2024  3:22 a. m.           2560 mscpx32r.dLL
-a----        1/4/2024  3:22 a. m.          14848 mscpxl32.dLL
-a----      13/8/2025  10:55 a. m.        1159040 msctf.dll
-a----        1/4/2024  3:22 a. m.           9216 msctfime.ime
-a----      18/5/2025  10:58 a. m.          71168 MsCtfMonitor.dll
-a----      18/5/2025  10:58 a. m.          70144 msctfp.dll
-a----      18/5/2025  10:58 a. m.         118784 msctfui.dll
-a----      18/5/2025  10:58 a. m.         689152 msctfuimanager.dll
-a----        1/4/2024  3:22 a. m.         152064 msdadiag.dll
-a----       28/2/2025  8:23 a. m.         137728 msdart.dll
-a----        1/4/2024  3:22 a. m.           5120 msdatsrc.tlb
-a----       28/2/2025  8:24 a. m.         459056 msdelta.dll
-a----        1/4/2024  3:22 a. m.          33000 msdmo.dll
-a----        1/4/2024  3:22 a. m.         450048 msdrm.dll
-a----       28/2/2025  8:24 a. m.         440320 msdt.exe
-a----      13/8/2025  10:55 a. m.         811008 msdtcprx.dll
-a----      13/8/2025  10:55 a. m.          13312 msdtcspoffln.dll
-a----      13/8/2025  10:55 a. m.         335872 msdtcuiu.dll
-a----        1/4/2024  3:22 a. m.          22528 msdtcVSp1res.dll
-a----      17/6/2025  10:27 a. m.          79800 MSDvbNP.ax
-a----      17/6/2025  10:26 a. m.           5632 msdxm.ocx
-a----       31/3/2024  3:29 p. m.          44032 msdxm.tlb
-a----        1/4/2024  3:22 a. m.         409600 msexch40.dll
-a----        1/4/2024  3:22 a. m.         343040 msexcl40.dll
-a----       28/2/2025  8:24 a. m.         683008 msfeeds.dll
-a----       28/2/2025  8:24 a. m.          68096 msfeedsbs.dll
-a----        1/4/2024  3:22 a. m.          13824 msfeedssync.exe
-a----       28/2/2025  8:24 a. m.         391168 MSFlacDecoder.dll
-a----       28/2/2025  8:24 a. m.         282624 MSFlacEncoder.dll
-a----      13/8/2025  10:55 a. m.        2883072 msftedit.dll
-a----        1/4/2024  3:22 a. m.          26400 msg711.acm
-a----       28/2/2025  8:24 a. m.          39376 msgsm32.acm
-a----       28/2/2025  8:24 a. m.          13312 mshta.exe
-a----      13/8/2025  10:55 a. m.       18721280 mshtml.dll
-a----       14/3/2025  7:58 p. m.        2755584 mshtml.tlb
-a----        1/4/2024  3:22 a. m.          64000 MshtmlDac.dll
-a----       28/2/2025  8:24 a. m.          80896 mshtmled.dll
-a----      17/6/2025  10:26 a. m.          49152 mshtmler.dll
-a----      13/8/2025  10:55 a. m.        2882448 msi.dll
-a----        1/4/2024  3:22 a. m.          15872 msidcrl40.dll
-a----       28/2/2025  8:23 a. m.          52736 msident.dll
-a----        1/4/2024  3:22 a. m.           9728 msidle.dll
-a----        1/4/2024  3:22 a. m.           5120 msidntld.dll
-a----      17/6/2025  10:26 a. m.         278016 msieftp.dll
-a----       28/2/2025  8:24 a. m.         145920 msiexec.exe
-a----      13/8/2025  10:55 a. m.         473088 msihnd.dll
-a----      18/5/2025  10:57 a. m.          17920 msiltcfg.dll
-a----       28/2/2025  8:24 a. m.           7168 msimg32.dll
-a----      13/8/2025  10:55 a. m.          26112 msimsg.dll
-a----        1/4/2024  3:22 a. m.          38400 msimtf.dll
-a----      13/8/2025  10:55 a. m.         348672 msinfo32.exe
-a----      18/5/2025  10:57 a. m.          55296 msisip.dll
-a----      13/8/2025  10:55 a. m.         205312 msIso.dll
-a----        1/4/2024  3:22 a. m.          10240 msiwer.dll
-a----        1/4/2024  3:22 a. m.        1318912 msjet40.dll
-a----        1/4/2024  3:22 a. m.         518144 msjetoledb40.dll
-a----        1/4/2024  3:22 a. m.           8704 msjint40.dll
-a----        1/4/2024  3:22 a. m.          83968 msjter40.dll
-a----        1/4/2024  3:22 a. m.         290816 msjtes40.dll
-a----      18/5/2025  10:58 a. m.         172032 mskeyprotcli.dll
-a----       28/2/2025  8:24 a. m.          52736 mskeyprotect.dll
-a----        1/4/2024  3:22 a. m.         164352 msls31.dll
-a----        1/4/2024  3:22 a. m.         241664 msltus40.dll
-a----        8/7/2025  4:26 p. m.         883272 msmpeg2ac3dec.dll
-a----      13/8/2025  10:55 a. m.         586752 msmpeg2adec.dll
-a----        8/7/2025  4:26 p. m.         780288 MSMPEG2ENC.DLL
-a----      13/8/2025  10:55 a. m.        2702360 msmpeg2vdec.dll
-a----      17/6/2025  10:27 a. m.         223176 MSNP.ax
-a----        8/7/2025  4:26 p. m.          64000 msobjs.dll
-a----      24/7/2019  10:43 a. m.          79736 msodbcdiag17.dll
-a----      24/7/2019  10:44 a. m.        1665400 msodbcsql17.dll
-a----       28/2/2025  8:24 a. m.          98816 msoert2.dll
-a----       28/6/2022  8:52 p. m.        2308096 msoledbsql.dll
-a----       1/4/2024  12:30 p. m.         150016 MSOpusDecoder.dll
-a----        1/4/2024  3:22 a. m.           2560 msorc32r.dll
-a----        1/4/2024  3:22 a. m.         162816 msorcl32.dll
-a----       28/2/2025  8:24 a. m.          48432 mspatcha.dll
-a----       28/2/2025  8:24 a. m.          67584 mspatchc.dll
-a----        1/4/2024  3:22 a. m.         377344 mspbde40.dll
-a----      13/8/2025  10:55 a. m.        1498624 MSPhotography.dll
-a----       28/2/2025  8:24 a. m.          48128 msports.dll
-a----      17/6/2025  10:26 a. m.          77312 msra.exe
-a----       28/2/2025  8:24 a. m.           7680 MsraLegacy.tlb
-a----       28/2/2025  8:24 a. m.          10752 msrating.dll
-a----        1/4/2024  3:22 a. m.         314368 msrd2x40.dll
-a----        1/4/2024  3:22 a. m.         354304 msrd3x40.dll
-a----        1/4/2024  3:22 a. m.         152064 msrdc.dll
-a----        1/4/2024  3:22 a. m.          52224 MsRdpWebAccess.dll
-a----        1/4/2024  3:22 a. m.         616960 msrepl40.dll
-a----       28/2/2025  8:24 a. m.          17408 msrle32.dll
-a----      13/8/2025  10:55 a. m.         119808 msscntrs.dll
-a----        1/4/2024  3:22 a. m.         103936 msscript.ocx
-a----      18/5/2025  10:58 a. m.          83968 mssign32.dll
-a----        1/4/2024  3:22 a. m.           9728 mssip32.dll
-a----      13/8/2025  10:55 a. m.          98816 mssitlb.dll
-a----      13/8/2025  10:55 a. m.        1081344 MsSpellCheckingFacility.dll
-a----      13/8/2025  10:55 a. m.         202752 mssph.dll
-a----      13/8/2025  10:55 a. m.          59904 mssprxy.dll
-a----      13/8/2025  10:55 a. m.        2579456 mssrch.dll
-a----      13/8/2025  10:55 a. m.         306176 mssvp.dll
-a----        1/4/2024  3:22 a. m.         117248 mstask.dll
-a----        1/4/2024  3:22 a. m.         273920 mstext40.dll
-a----      13/8/2025  10:55 a. m.        1214464 mstsc.exe
-a----      13/8/2025  10:55 a. m.        8334848 mstscax.dll
-a----      18/5/2025  10:58 a. m.         228352 msutb.dll
-a----      13/8/2025  10:55 a. m.         519040 msv1_0.dll
-a----        1/4/2024  3:22 a. m.        1436032 msvbvm60.dll
-a----       14/3/2025  7:58 p. m.          66048 msvcirt.dll
-a----       18/3/2010  8:15 a. m.         421200 msvcp100.dll
-a----       26/7/2012  6:08 p. m.         534480 msvcp110.dll
-a----        1/4/2024  3:22 a. m.         425552 msvcp110_win.dll
-a----       5/10/2013  1:38 a. m.         455328 msvcp120.dll
-a----        1/4/2024  3:22 a. m.         485576 msvcp120_clr0400.dll
-a----       11/6/2025  5:25 a. m.         447616 msvcp140.dll
-a----      20/10/2024  3:58 p. m.         721976 msvcp140d.dll
-a----      20/10/2024  3:58 p. m.          90168 msvcp140d_atomic_wait.dll
-a----      20/10/2024  3:58 p. m.          22088 msvcp140d_codecvt_ids.dll
-a----       11/6/2025  5:25 a. m.          33896 msvcp140_1.dll
-a----      20/10/2024  3:58 p. m.          25656 msvcp140_1d.dll
-a----       11/6/2025  5:25 a. m.         294992 msvcp140_2.dll
-a----      20/10/2024  3:58 p. m.         295992 msvcp140_2d.dll
-a----       11/6/2025  5:25 a. m.          47240 msvcp140_atomic_wait.dll
-a----        1/4/2024  3:22 a. m.         439200 msvcp140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          30824 msvcp140_codecvt_ids.dll
-a----        1/4/2024  3:22 a. m.         467456 msvcp60.dll
-a----      13/8/2025  10:55 a. m.         505736 msvcp_win.dll
-a----       18/3/2010  8:15 a. m.         770384 msvcr100.dll
-a----        1/4/2024  3:22 a. m.          12704 msvcr100_clr0400.dll
-a----       26/7/2012  6:08 p. m.         862664 msvcr110.dll
-a----       5/10/2013  1:38 a. m.         970912 msvcr120.dll
-a----        1/4/2024  3:22 a. m.         987840 msvcr120_clr0400.dll
-a----      13/8/2025  10:55 a. m.         809408 msvcrt.dll
-a----        1/4/2024  3:22 a. m.         253952 msvcrt20.dll
-a----        1/4/2024  3:22 a. m.          60928 msvcrt40.dll
-a----        1/4/2024  3:22 a. m.         128512 msvfw32.dll
-a----       28/2/2025  8:24 a. m.          37888 msvidc32.dll
-a----      18/5/2025  10:58 a. m.        2192384 MSVidCtl.dll
-a----       28/2/2025  8:24 a. m.         585208 MSVideoDSP.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVP9DEC.dll
-a----      13/8/2025  10:55 a. m.        1153344 msvproc.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVPXENC.dll
-a----       14/3/2025  7:58 p. m.         209240 MSWB7.dll
-a----        1/4/2024  3:22 a. m.         866816 mswdat10.dll
-a----       1/4/2024  12:30 p. m.         346112 mswmdm.dll
-a----      13/8/2025  10:55 a. m.         327584 mswsock.dll
-a----        1/4/2024  3:22 a. m.         640512 mswstr10.dll
-a----        1/4/2024  3:22 a. m.         476672 msxbde40.dll
-a----      18/5/2025  10:58 a. m.        1371648 msxml3.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml3r.dll
-a----      18/5/2025  10:58 a. m.        1820784 msxml6.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml6r.dll
-a----        1/4/2024  3:22 a. m.          26624 msyuv.dll
-a----      13/8/2025  10:55 a. m.         223648 MTF.dll
-a----       28/2/2025  8:24 a. m.         125440 mtstocom.exe
-a----      13/8/2025  10:55 a. m.         440832 mtxclu.dll
-a----        1/4/2024  3:22 a. m.          26112 mtxdm.dll
-a----        1/4/2024  3:22 a. m.           8704 mtxex.dll
-a----        1/4/2024  3:22 a. m.          30720 mtxlegih.dll
-a----      17/6/2025  10:26 a. m.         147456 mtxoci.dll
-a----       28/2/2025  8:24 a. m.          15872 muifontsetup.dll
-a----      18/5/2025  10:57 a. m.          72704 MuiUnattend.exe
-a----       28/2/2025  8:24 a. m.          91648 mycomput.dll
-a----        1/4/2024  3:22 a. m.          44032 mydocs.dll
-a----      13/8/2025  10:55 a. m.          55192 NAPCRYPT.DLL
-a----        1/4/2024  3:22 a. m.          69272 NapiNSP.dll
-a----      18/5/2025  10:58 a. m.         839680 NaturalLanguage6.dll
-a----       1/4/2024  12:30 p. m.          20480 NcaApi.dll
-a----        1/4/2024  3:22 a. m.          21504 NcdProp.dll
-a----        1/4/2024  3:22 a. m.          39936 nci.dll
-a----      17/6/2025  10:27 a. m.          60928 ncobjapi.dll
-a----        1/4/2024  3:22 a. m.         100864 ncpa.cpl
-a----      13/8/2025  10:55 a. m.         154016 ncrypt.dll
-a----      13/8/2025  10:55 a. m.         434688 ncryptprov.dll
-a----       28/2/2025  8:24 a. m.         124016 ncryptsslp.dll
-a----       28/2/2025  8:24 a. m.          66048 ndadmin.exe
-a----        1/4/2024  3:22 a. m.          10752 nddeapi.dll
-a----      13/8/2025  10:55 a. m.         301568 ndfapi.dll
-a----        1/4/2024  3:22 a. m.          36864 ndfetw.dll
-a----        1/4/2024  3:22 a. m.            565 NdfEventView.xml
-a----        1/4/2024  3:22 a. m.          86016 ndfhcdiscovery.dll
-a----        1/4/2024  3:22 a. m.          20992 ndproxystub.dll
-a----        8/7/2025  4:26 p. m.         128512 negoexts.dll
-a----      17/6/2025  10:26 a. m.          50688 net.exe
-a----        1/4/2024  3:22 a. m.         143872 net1.exe
-a----        1/4/2024  3:22 a. m.          75928 netapi32.dll
-a----        1/4/2024  3:22 a. m.          16384 netbios.dll
-a----        1/4/2024  3:22 a. m.          23552 netbtugc.exe
-a----       28/2/2025  8:24 a. m.         181760 netcenter.dll
-a----        1/4/2024  3:22 a. m.          67072 NetCfgNotifyObjectHost.exe
-a----        1/4/2024  3:22 a. m.          88480 netcfgx.dll
-a----        1/4/2024  3:22 a. m.         255488 netdiagfx.dll
-a----       28/2/2025  8:24 a. m.          88064 NetDriverInstall.dll
-a----      17/6/2025  10:26 a. m.          20480 netevent.dll
-a----      18/5/2025  10:58 a. m.          94720 netfxperf.dll
-a----      17/6/2025  10:26 a. m.           2560 neth.dll
-a----        8/7/2025  4:26 p. m.         137728 netid.dll
-a----      13/8/2025  10:55 a. m.         179712 netiohlp.dll
-a----       28/2/2025  8:24 a. m.          29184 netiougc.exe
-a----       28/2/2025  8:23 a. m.         158720 netjoin.dll
-a----      13/8/2025  10:55 a. m.         862208 netlogon.dll
-a----      17/6/2025  10:26 a. m.           2560 netmsg.dll
-a----      17/6/2025  10:26 a. m.         207872 netplwiz.dll
-a----       28/2/2025  8:23 a. m.          38400 Netplwiz.exe
-a----        8/7/2025  4:26 p. m.         354816 netprofm.dll
-a----        1/4/2024  3:22 a. m.          55296 netprovfw.dll
-a----        1/4/2024  3:22 a. m.          57856 netprovisionsp.dll
-a----      13/8/2025  10:55 a. m.         171392 NetSetupApi.dll
-a----      13/8/2025  10:55 a. m.         650624 NetSetupEngine.dll
-a----      17/6/2025  10:26 a. m.         405504 NetSetupShim.dll
-a----      13/8/2025  10:55 a. m.          87040 netsh.exe
-a----      18/5/2025  10:58 a. m.         463872 netshell.dll
-a----      13/8/2025  10:55 a. m.          38912 NETSTAT.EXE
-a----      13/8/2025  10:55 a. m.         464384 nettrace.dll
-a----      13/8/2025  10:55 a. m.         137960 nettracehelper.dll
-a----       28/2/2025  8:24 a. m.          39328 netutils.dll
-a----      18/5/2025  10:57 a. m.         113152 NetworkCollectionAgent.dll
-a----        1/4/2024  3:22 a. m.          70144 networkexplorer.dll
-a----      31/3/2024  12:46 p. m.         107520 networkhelper.dll
-a----        1/4/2024  3:22 a. m.          52736 networkitemfactory.dll
-a----      13/8/2025  10:55 a. m.         267264 newdev.dll
-a----       28/2/2025  8:24 a. m.          68096 newdev.exe
-a----      13/8/2025  10:55 a. m.         614912 ngccredprov.dll
-a----      18/5/2025  10:58 a. m.         176640 ngckeyenum.dll
-a----      13/8/2025  10:55 a. m.         155136 ngcksp.dll
-a----        1/4/2024  3:22 a. m.          64512 ngclocal.dll
-a----      13/8/2025  10:55 a. m.         397312 ngcutils.dll
-a----      13/8/2025  10:55 a. m.         382464 ninput.dll
-a----      13/8/2025  10:55 a. m.          24064 nlaapi.dll
-a----      13/8/2025  10:55 a. m.         127488 nlansp_c.dll
-a----      13/8/2025  10:55 a. m.         199064 nlhtml.dll
-a----       28/2/2025  8:23 a. m.         158208 nlmgp.dll
-a----      13/8/2025  10:55 a. m.          19456 nlmproxy.dll
-a----      13/8/2025  10:55 a. m.          17920 nlmsprep.dll
-a----        8/7/2025  4:26 p. m.          94592 nlsbres.dll
-a----        1/4/2024  3:22 a. m.        1541120 NlsData0000.dll
-a----      18/5/2025  10:58 a. m.        9604096 NlsData000a.dll
-a----       28/2/2025  8:24 a. m.          10752 Nlsdl.dll
-a----      18/5/2025  10:58 a. m.         185344 NmaDirect.dll
-a----        1/4/2024  3:24 a. m.            741 NOISE.DAT
-a----      18/5/2025  10:58 a. m.          79872 noise.dll
-a----        1/4/2024  3:22 a. m.           5120 normaliz.dll
-a----      18/5/2025  10:58 a. m.         307200 notepad.exe
-a----        1/4/2024  3:22 a. m.          48640 npmproxy.dll
-a----        8/7/2025  4:26 p. m.         173056 NPSM.dll
-a----      18/5/2025  10:58 a. m.         132096 NPSMDesktopProvider.dll
-a----       28/2/2025  8:24 a. m.           8192 nrtapi.dll
-a----      13/8/2025  10:55 a. m.          83208 nshdnsclient.dll
-a----      13/8/2025  10:55 a. m.          86816 nshhttp.dll
-a----        1/4/2024  3:22 a. m.         335360 nshipsec.dll
-a----      13/8/2025  10:55 a. m.         673792 nshwfp.dll
-a----      13/8/2025  10:55 a. m.          21752 nsi.dll
-a----      13/8/2025  10:55 a. m.          79360 nslookup.exe
-a----       28/2/2025  8:24 a. m.         164272 ntasn1.dll
-a----      13/8/2025  10:55 a. m.        1812520 ntdll.dll
-a----        1/4/2024  3:22 a. m.          99328 ntdsapi.dll
-a----       28/2/2025  8:24 a. m.          67584 ntlanman.dll
-a----        1/4/2024  3:22 a. m.          17920 ntlanui2.dll
-a----      13/8/2025  10:55 a. m.          59992 NtlmShared.dll
-a----      17/6/2025  10:27 a. m.         156104 ntmarta.dll
-a----      13/8/2025  10:55 a. m.         391168 ntprint.dll
-a----       28/2/2025  8:24 a. m.          62464 ntprint.exe
-a----      13/8/2025  10:55 a. m.         533504 ntshrui.dll
-a----      17/6/2025  10:27 a. m.          16896 ntvdm64.dll
-a----        1/4/2024  3:22 a. m.         571904 objsel.dll
-a----       28/2/2025  8:24 a. m.         131584 occache.dll
-a----      13/8/2025  10:55 a. m.         200704 ocsetapi.dll
-a----      18/5/2025  10:58 a. m.         659456 odbc32.dll
-a----      18/5/2025  10:58 a. m.          72704 odbcad32.exe
-a----        1/4/2024  3:22 a. m.          41472 odbcbcp.dll
-a----       28/2/2025  8:24 a. m.          24576 odbcconf.dll
-a----        1/4/2024  3:22 a. m.          22016 odbcconf.exe
-a----        1/4/2024  3:22 a. m.           4453 odbcconf.rsp
-a----        1/4/2024  3:22 a. m.         111104 odbccp32.dll
-a----        1/4/2024  3:22 a. m.          72192 odbccr32.dll
-a----        1/4/2024  3:22 a. m.          73216 odbccu32.dll
-a----       28/2/2025  8:24 a. m.         225280 odbcint.dll
-a----        1/4/2024  3:22 a. m.          10752 odbcji32.dll
-a----        1/4/2024  3:22 a. m.         325120 odbcjt32.dll
-a----        1/4/2024  3:22 a. m.         129024 odbctrac.dll
-a----        1/4/2024  3:22 a. m.           9216 oddbse32.dll
-a----        1/4/2024  3:22 a. m.           9216 odexl32.dll
-a----        1/4/2024  3:22 a. m.           9216 odfox32.dll
-a----        1/4/2024  3:22 a. m.           9216 odpdx32.dll
-a----        1/4/2024  3:22 a. m.           9216 odtext32.dll
-a----      17/6/2025  10:26 a. m.          99248 oemlicense.dll
-a----      13/8/2025  10:55 a. m.         312224 offfilt.dll
-a----      17/6/2025  10:26 a. m.          94128 offlinelsa.dll
-a----       28/2/2025  8:24 a. m.         251296 offlinesam.dll
-a----       14/3/2025  7:58 p. m.          67072 offreg.dll
-a----        1/4/2024  3:22 a. m.          38400 oflc-nz.rs
-a----        1/4/2024  3:22 a. m.           8960 ole2.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2disp.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2nls.dll
-a----      13/8/2025  10:55 a. m.        1417808 ole32.dll
-a----      13/8/2025  10:55 a. m.         379904 oleacc.dll
-a----       14/3/2025  7:58 p. m.          10752 oleacchooks.dll
-a----      17/6/2025  10:26 a. m.           4608 oleaccrc.dll
-a----      13/8/2025  10:55 a. m.         665320 oleaut32.dll
-a----      17/6/2025  10:26 a. m.         117760 olecli32.dll
-a----       28/2/2025  8:24 a. m.         169984 oledlg.dll
-a----      18/5/2025  10:58 a. m.         137728 oleprn.dll
-a----      13/8/2025  10:55 a. m.         152576 olepro32.dll
-a----      18/5/2025  10:57 a. m.          66560 olesvr32.dll
-a----       28/2/2025  8:24 a. m.          89600 olethk32.dll
-a----      18/5/2025  10:57 a. m.         187040 omadmapi.dll
-a----        1/4/2024  3:22 a. m.          33792 OnDemandBrokerClient.dll
-a----       28/2/2025  8:24 a. m.          60928 OnDemandConnRouteHelper.dll
-a----      13/8/2025  10:55 a. m.         306864 OneCoreCommonProxyStub.dll
-a----      13/8/2025  10:55 a. m.        2668792 OneCoreUAPCommonProxyStub.dll
-a----      18/5/2025  10:58 a. m.         143360 OneSettingsClient.dll
-a----      13/8/2025  10:55 a. m.         208896 onex.dll
-a----        1/4/2024  3:22 a. m.          99840 onexui.dll
-a----       28/2/2025  8:24 a. m.        8300816 onnxruntime.dll
-a----      18/5/2025  10:57 a. m.        1543680 OpcServices.dll
-a----        1/4/2024  3:24 a. m.          66560 opencl.dll
-a----      17/6/2025  10:26 a. m.          62464 openfiles.exe
-a----      13/8/2025  10:55 a. m.         835072 opengl32.dll
-a----      18/5/2025  10:58 a. m.         131760 OpenWith.exe
-a----        1/4/2024  3:22 a. m.          44032 OposHost.exe
-a----        1/4/2024  3:22 a. m.         732000 ortcengine.dll
-a----        1/4/2024  3:22 a. m.          22016 osbaseln.dll
-a----        1/4/2024  3:22 a. m.           8192 osuninst.dll
-a----      13/8/2025  10:55 a. m.         103296 p9np.dll
-a----        1/4/2024  3:22 a. m.          36352 PackagedCWALauncher.exe
-a----        1/4/2024  3:22 a. m.          85504 packager.dll
-a----        1/4/2024  3:22 a. m.          12800 panmap.dll
-a----      18/5/2025  10:58 a. m.          59424 PasswordOnWakeSettingFlyout.exe
-a----      13/8/2025  10:55 a. m.          20480 PATHPING.EXE
-a----        1/4/2024  3:22 a. m.          54784 pautoenr.dll
-a----        1/4/2024  3:22 a. m.         709632 PayloadRestrictions.dll
-a----        1/4/2024  3:22 a. m.          13824 PaymentMediatorServiceProxy.dll
-a----      13/8/2025  10:55 a. m.          61952 pcacli.dll
-a----      13/8/2025  10:55 a. m.         311808 pcaui.dll
-a----      13/8/2025  10:55 a. m.         224768 pcaui.exe
-a----        1/4/2024  3:22 a. m.          13824 pcbp.rs
-a----        1/4/2024  3:22 a. m.            150 pcl.sep
-a----      13/8/2025  10:55 a. m.         922504 PCPKsp.dll
-a----      13/8/2025  10:55 a. m.         249344 pcrpf.dll
-a----      13/8/2025  10:55 a. m.          47104 PCShellCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.          23624 pcwum.dll
-a----       14/3/2025  7:58 p. m.         235008 pdh.dll
-a----      17/6/2025  10:26 a. m.         104448 pdhui.dll
-a----       28/2/2025  8:24 a. m.         194560 PeerDist.dll
-a----        8/7/2025  4:26 p. m.         440320 PeerDistSh.dll
-a----        1/4/2024  3:22 a. m.          19456 pegi-pt.rs
-a----        1/4/2024  3:22 a. m.          19456 pegi.rs
-a----       14/3/2025  7:58 p. m.          75776 PeopleAPIs.dll
-a----        1/4/2024  3:22 a. m.          12288 PerceptionSimulation.ProxyStubs.dll
-a----       8/10/2022  7:40 a. m.          75696 perf-MSSQL16.MSSQLSERVER-sqlagtctr.dll
-a----       8/10/2022  7:40 a. m.         128944 perf-MSSQLSERVER-sqlctr16.0.1000.6.dll
-a----        1/4/2024  3:22 a. m.          40960 perfdisk.dll
-a----      17/6/2025  10:26 a. m.          22016 perfhost.exe
-a----       28/2/2025  8:24 a. m.         150016 perfmon.exe
-a----        1/4/2024  3:22 a. m.         145519 perfmon.msc
-a----        1/4/2024  3:22 a. m.          46080 perfnet.dll
-a----        1/4/2024  3:22 a. m.          39424 perfos.dll
-a----        1/4/2024  3:22 a. m.          40448 perfproc.dll
-a----       28/2/2025  8:24 a. m.          52736 perfts.dll
-a----      17/6/2025  10:27 a. m.          46584 pfclient.dll
-a----        1/4/2024  3:22 a. m.         169472 PhoneCallHistoryApis.dll
-a----      13/8/2025  10:55 a. m.         492032 PhoneOm.dll
-a----       14/3/2025  7:58 p. m.          63488 PhonePlatformAbstraction.dll
-a----        8/7/2025  4:26 p. m.         312832 Phoneutil.dll
-a----        1/4/2024  3:22 a. m.           2560 PhoneutilRes.dll
-a----      17/6/2025  10:26 a. m.         523776 PhotoMetadataHandler.dll
-a----      18/5/2025  10:58 a. m.         518656 PhotoScreensaver.scr
-a----       14/3/2025  7:58 p. m.         288768 photowiz.dll
-a----      18/5/2025  10:58 a. m.         111664 PickerHost.exe
-a----      18/5/2025  10:57 a. m.         285184 PickerPlatform.dll
-a----       28/2/2025  8:24 a. m.          40448 pid.dll
-a----      17/6/2025  10:27 a. m.         884152 pidgenx.dll
-a----        1/4/2024  3:22 a. m.          35840 pifmgr.dll
-a----        1/4/2024  3:22 a. m.          52224 PimIndexMaintenanceClient.dll
-a----       28/2/2025  8:24 a. m.         801792 Pimstore.dll
-a----        1/4/2024  3:22 a. m.          19456 PING.EXE
-a----      13/8/2025  10:55 a. m.         249344 PkgMgr.exe
-a----      18/5/2025  10:58 a. m.         249344 pku2u.dll
-a----        8/7/2025  4:26 p. m.        1612800 pla.dll
-a----        1/4/2024  3:22 a. m.          68608 playlistfolder.dll
-a----      18/5/2025  10:58 a. m.         113664 PlaySndSrv.dll
-a----       28/2/2025  8:24 a. m.         265216 PlayToDevice.dll
-a----      18/5/2025  10:58 a. m.         356352 PlayToManager.dll
-a----        1/4/2024  3:22 a. m.         141312 playtomenu.dll
-a----       28/2/2025  8:24 a. m.         235008 PlayToReceiver.dll
-a----        1/4/2024  3:22 a. m.          34304 PlayToStatusProvider.dll
-a----       28/2/2025  8:24 a. m.          60928 pngfilt.dll
-a----      13/8/2025  10:55 a. m.         648728 policymanager.dll
-a----        1/4/2024  3:22 a. m.         281600 polstore.dll
-a----       28/2/2025  8:23 a. m.          76288 popkeycli.dll
-a----       1/8/2025  11:34 p. m.         508928 poqexec.exe
-a----       1/4/2024  12:30 p. m.         516608 PortableDeviceApi.dll
-a----       1/4/2024  12:30 p. m.         113664 PortableDeviceClassExtension.dll
-a----       1/4/2024  12:30 p. m.          60928 PortableDeviceConnectApi.dll
-a----       1/4/2024  12:30 p. m.          64000 PortableDeviceStatus.dll
-a----        1/4/2024  3:22 a. m.         135168 PortableDeviceSyncProvider.dll
-a----       1/4/2024  12:30 p. m.         148992 PortableDeviceTypes.dll
-a----      13/8/2025  10:55 a. m.         184832 PortableDeviceWiaCompat.dll
-a----       28/2/2025  8:24 a. m.          55296 POSyncServices.dll
-a----        1/4/2024  3:22 a. m.          36864 pots.dll
-a----      18/5/2025  10:58 a. m.         236544 powercfg.cpl
-a----      13/8/2025  10:55 a. m.         168448 powercfg.exe
-a----      18/5/2025  10:58 a. m.         144384 powercpl.dll
-a----      18/5/2025  10:58 a. m.         342544 powrprof.dll
-a----      18/5/2025  10:58 a. m.         243712 PresentationHost.exe
-a----        1/4/2024  3:22 a. m.          61440 PresentationHostProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 prevhost.exe
-a----      17/6/2025  10:26 a. m.          14336 prflbmsg.dll
-a----        1/4/2024  3:22 a. m.          15360 print.exe
-a----      13/8/2025  10:55 a. m.         451072 Print.PrintSupport.Source.dll
-a----      13/8/2025  10:55 a. m.          79872 Print.Workflow.Source.dll
-a----      13/8/2025  10:54 a. m.        3389952 PrintConfig.dll
-a----        1/4/2024  3:22 a. m.          59904 PrintPlatformConfig.dll
-a----      18/5/2025  10:58 a. m.         539136 PrintRenderAPIHost.DLL
-a----      13/8/2025  10:55 a. m.         654336 printui.dll
-a----        1/4/2024  3:22 a. m.          62464 printui.exe
-a----      13/8/2025  10:55 a. m.         496640 PrintWorkflowService.dll
-a----      18/5/2025  10:58 a. m.         111104 PrintWSDAHost.dll
-a----        1/4/2024  3:22 a. m.         130560 prncache.dll
-a----      13/8/2025  10:55 a. m.         223744 prnfldr.dll
-a----      13/8/2025  10:55 a. m.         329728 prnntfy.dll
-a----      13/8/2025  10:55 a. m.         196608 prntvpt.dll
-a----      13/8/2025  10:55 a. m.         110072 profapi.dll
-a----        8/7/2025  4:26 p. m.         150368 profext.dll
-a----      13/8/2025  10:55 a. m.         889456 propsys.dll
-a----        1/4/2024  3:22 a. m.          45056 proquota.exe
-a----       28/2/2025  8:24 a. m.         546816 provcore.dll
-a----       14/3/2025  7:58 p. m.          61440 provisioningcommandscsp.dll
-a----       14/3/2025  7:58 p. m.          50176 provlaunch.exe
-a----       14/3/2025  7:58 p. m.          86528 provmigrate.dll
-a----      18/5/2025  10:58 a. m.         285696 provplatformdesktop.dll
-a----       28/2/2025  8:23 a. m.         241664 provthrd.dll
-a----        1/4/2024  3:22 a. m.         118272 ProximityCommon.dll
-a----        1/4/2024  3:22 a. m.          14848 ProximityCommonPal.dll
-a----        1/4/2024  3:22 a. m.          23552 ProximityRtapiPal.dll
-a----       14/3/2025  7:58 p. m.          69120 prvdmofcomp.dll
-a----        8/7/2025  4:26 p. m.          14848 prxyqry.dll
-a----        1/4/2024  3:22 a. m.          18040 psapi.dll
-a----        1/4/2024  3:22 a. m.             51 pscript.sep
-a----        1/4/2024  3:22 a. m.          71584 PSHED.DLL
-a----      18/5/2025  10:58 a. m.         502784 psisdecd.dll
-a----      17/6/2025  10:27 a. m.          92088 psisrndr.ax
-a----        1/4/2024  3:22 a. m.          43008 PSModuleDiscoveryProvider.dll
-a----      13/8/2025  10:55 a. m.         332288 psr.exe
-a----        1/4/2024  3:22 a. m.          14336 pstorec.dll
-a----      13/8/2025  10:55 a. m.         227840 puiapi.dll
-a----        1/4/2024  3:22 a. m.         363520 puiobj.dll
-a----       28/2/2025  8:24 a. m.          61440 pwrshplugin.dll
-a----        1/4/2024  3:22 a. m.          24576 pwrshsip.dll
-a----        1/4/2024  3:22 a. m.         134656 qasf.dll
-a----        1/4/2024  3:22 a. m.         222720 qcap.dll
-a----       28/2/2025  8:24 a. m.         303104 qdv.dll
-a----      18/5/2025  10:57 a. m.         572928 qdvd.dll
-a----        1/4/2024  3:22 a. m.         580096 qedit.dll
-a----        1/4/2024  3:22 a. m.           2560 qedwipes.dll
-a----      18/5/2025  10:57 a. m.        1506304 quartz.dll
-a----      18/5/2025  10:57 a. m.         151480 Query.dll
-a----      18/5/2025  10:58 a. m.         273408 qwave.dll
-a----        1/4/2024  3:22 a. m.          32768 RacEngn.dll
-a----       28/2/2025  8:24 a. m.         134144 racpldlg.dll
-a----        1/4/2024  3:22 a. m.          92672 radardt.dll
-a----       28/2/2025  8:24 a. m.          65024 radarrs.dll
-a----      17/6/2025  10:27 a. m.         295936 RADCUI.dll
-a----        1/4/2024  3:22 a. m.          13312 rasadhlp.dll
-a----      13/8/2025  10:55 a. m.         987648 rasapi32.dll
-a----      18/5/2025  10:58 a. m.          16384 rasautou.exe
-a----        8/7/2025  4:26 p. m.         178176 raschap.dll
-a----        8/7/2025  4:26 p. m.          87040 raschapext.dll
-a----        1/4/2024  3:22 a. m.           1820 rasctrnm.h
-a----        1/4/2024  3:22 a. m.          19968 rasctrs.dll
-a----        1/4/2024  3:22 a. m.          70656 rasdiag.dll
-a----        8/7/2025  4:26 p. m.          19968 rasdial.exe
-a----        8/7/2025  4:26 p. m.         357888 rasdlg.dll
-a----       28/2/2025  8:24 a. m.         116224 raserver.exe
-a----        8/7/2025  4:26 p. m.         287232 rasgcw.dll
-a----      13/8/2025  10:55 a. m.         172544 rasman.dll
-a----      13/8/2025  10:55 a. m.         308224 rasmontr.dll
-a----      13/8/2025  10:55 a. m.          35840 rasphone.exe
-a----        8/7/2025  4:26 p. m.          57344 rasplap.dll
-a----        8/7/2025  4:26 p. m.         297984 rasppp.dll
-a----        8/7/2025  4:26 p. m.         260096 rastapi.dll
-a----      13/8/2025  10:55 a. m.         585728 rastls.dll
-a----      13/8/2025  10:55 a. m.         284672 rastlsext.dll
-a----      13/8/2025  10:55 a. m.        1688464 rdpbase.dll
-a----        8/7/2025  4:26 p. m.         302752 rdpendp.dll
-a----       28/2/2025  8:24 a. m.          49152 RdpSa.exe
-a----        1/4/2024  3:22 a. m.          34816 RdpSaProxy.exe
-a----        1/4/2024  3:22 a. m.           9728 RdpSaPs.dll
-a----        1/4/2024  3:22 a. m.          28672 RdpSaUacHelper.exe
-a----      13/8/2025  10:55 a. m.        2069888 rdpserverbase.dll
-a----      13/8/2025  10:55 a. m.        1417728 rdpsharercom.dll
-a----        1/4/2024  3:22 a. m.         237568 rdpviewerax.dll
-a----        1/4/2024  3:22 a. m.          43008 rdrleakdiag.exe
-a----       28/2/2025  8:24 a. m.          74240 rdvvmtransport.dll
-a----      13/8/2025  10:55 a. m.         650640 ReAgent.dll
-a----      13/8/2025  10:55 a. m.          88064 ReAgentc.exe
-a----        1/4/2024  3:22 a. m.          12800 recover.exe
-a----        8/7/2025  4:26 p. m.          64512 reg.exe
-a----        1/4/2024  3:22 a. m.         207360 regapi.dll
-a----       28/2/2025  8:24 a. m.          43520 RegCtrl.dll
-a----      13/8/2025  10:55 a. m.         538112 regedit.exe
-a----       28/2/2025  8:24 a. m.          10752 regedt32.exe
-a----       28/2/2025  8:24 a. m.          41984 regini.exe
-a----        1/4/2024  3:22 a. m.          24576 Register-CimProvider.exe
-a----      13/8/2025  10:55 a. m.          76288 regsvr32.exe
-a----        8/7/2025  4:26 p. m.          34640 reguwpapi.dll
-a----      13/8/2025  10:55 a. m.          62976 ReInfo.dll
-a----        1/4/2024  3:22 a. m.         123904 rekeywiz.exe
-a----        1/4/2024  3:22 a. m.          48128 relog.exe
-a----      18/5/2025  10:57 a. m.          76560 remoteaudioendpoint.dll
-a----       28/2/2025  8:24 a. m.          95744 remotepg.dll
-a----      13/8/2025  10:55 a. m.          89600 remotesp.tsp
-a----        1/4/2024  3:22 a. m.          61952 RemoveDeviceContextHandler.dll
-a----        1/4/2024  3:22 a. m.          10240 RemoveDeviceElevated.dll
-a----        1/4/2024  3:22 a. m.           6656 rendezvousSession.tlb
-a----        1/4/2024  3:22 a. m.          19456 replace.exe
-a----       1/4/2024  12:30 p. m.         631104 RESAMPLEDMO.DLL
-a----       28/2/2025  8:24 a. m.         111616 resmon.exe
-a----        1/4/2024  3:22 a. m.          57920 ResourcePolicyClient.dll
-a----        1/4/2024  3:22 a. m.            714 RestartManager.mof
-a----        1/4/2024  3:22 a. m.            176 RestartManagerUninstall.mof
-a----      13/8/2025  10:55 a. m.         353792 resutils.dll
-a----       28/2/2025  8:24 a. m.         159744 rgb9rast.dll
-a----        1/4/2024  3:22 a. m.         498688 riched20.dll
-a----        1/4/2024  3:22 a. m.           8704 riched32.dll
-a----      17/6/2025  10:27 a. m.         530432 RMActivate.exe
-a----      17/6/2025  10:27 a. m.         548352 RMActivate_isv.exe
-a----      17/6/2025  10:27 a. m.         470016 RMActivate_ssp.exe
-a----      17/6/2025  10:27 a. m.         471040 RMActivate_ssp_isv.exe
-a----        8/7/2025  4:26 p. m.         151928 rmclient.dll
-a----      18/5/2025  10:58 a. m.          15872 RmClient.exe
-a----        1/4/2024  3:22 a. m.          11768 rnr20.dll
-a----      13/8/2025  10:55 a. m.         184832 Robocopy.exe
-a----       14/3/2025  7:58 p. m.         184440 rometadata.dll
-a----       28/2/2025  8:24 a. m.          19968 ROUTE.EXE
-a----        1/4/2024  3:22 a. m.         157696 rpchttp.dll
-a----        1/4/2024  3:22 a. m.           9216 RpcNs4.dll
-a----      13/8/2025  10:55 a. m.          84992 rpcnsh.dll
-a----       28/2/2025  8:24 a. m.          27136 RpcPing.exe
-a----      13/8/2025  10:55 a. m.         772208 rpcrt4.dll
-a----      13/8/2025  10:55 a. m.          57408 RpcRtRemote.dll
-a----       1/4/2024  12:30 p. m.          41984 rrinstaller.exe
-a----      13/8/2025  10:55 a. m.         203024 rsaenh.dll
-a----        1/4/2024  3:22 a. m.         130048 rshx32.dll
-a----       1/4/2024  12:30 p. m.          43566 rsop.msc
-a----        8/7/2025  4:26 p. m.         201728 RstrtMgr.dll
-a----      13/8/2025  10:55 a. m.         131584 rtffilt.dll
-a----       14/5/2025  6:39 p. m.         268248 RTHDASIO.dll
-a----        8/7/2025  4:26 p. m.         164352 rtm.dll
-a----        1/4/2024  3:22 a. m.         915296 rtmcodecs.dll
-a----      18/5/2025  10:58 a. m.         364544 RTMediaFrame.dll
-a----        1/4/2024  3:22 a. m.          55376 rtmmvrortc.dll
-a----        1/4/2024  3:22 a. m.         980320 rtmpal.dll
-a----        1/4/2024  3:22 a. m.        3860832 rtmpltfm.dll
-a----       28/2/2025  8:24 a. m.          58880 rtutils.dll
-a----      13/8/2025  10:55 a. m.         212312 RTWorkQ.dll
-a----        1/4/2024  3:22 a. m.          18944 runas.exe
-a----      17/6/2025  10:26 a. m.          42496 rundll32.exe
-a----        1/4/2024  3:22 a. m.          25088 RunLegacyCPLElevated.exe
-a----      13/8/2025  10:55 a. m.          96256 runonce.exe
-a----      13/8/2025  10:55 a. m.          74752 samcli.dll
-a----      13/8/2025  10:55 a. m.         105984 samlib.dll
-a----       14/3/2025  7:58 p. m.          10240 sas.dll
-a----      13/8/2025  10:55 a. m.         761344 sbe.dll
-a----       28/2/2025  8:24 a. m.         160768 sbeio.dll
-a----        1/4/2024  3:22 a. m.          66048 sberes.dll
-a----        8/7/2025  4:26 p. m.          66048 sc.exe
-a----        1/4/2024  3:22 a. m.         249856 scansetting.dll
-a----       14/3/2025  7:58 p. m.          69120 SCardDlg.dll
-a----      18/5/2025  10:58 a. m.         259072 scecli.dll
-a----      13/8/2025  10:55 a. m.         452096 scesrv.dll
-a----      13/8/2025  10:55 a. m.         557056 schannel.dll
-a----        1/4/2024  3:22 a. m.          18432 schedcli.dll
-a----      17/6/2025  10:26 a. m.         230912 schtasks.exe
-a----       28/2/2025  8:24 a. m.         256512 scksp.dll
-a----        1/4/2024  3:22 a. m.          73216 scripto.dll
-a----        1/4/2024  3:22 a. m.          34304 scrnsave.scr
-a----      13/8/2025  10:55 a. m.         197120 scrobj.dll
-a----       1/4/2024  12:30 p. m.         471552 scrptadm.dll
-a----      13/8/2025  10:55 a. m.         175616 scrrun.dll
-a----      13/8/2025  10:55 a. m.         226304 sdbinst.exe
-a----       28/2/2025  8:24 a. m.          64512 sdchange.exe
-a----        8/7/2025  4:26 p. m.         243712 sdiageng.dll
-a----        1/4/2024  3:22 a. m.          43520 sdiagnhost.exe
-a----        1/4/2024  3:22 a. m.         151552 sdiagprv.dll
-a----       14/3/2025  7:58 p. m.         444928 sdohlp.dll
-a----      13/8/2025  10:55 a. m.         331264 Search.ProtocolHandler.MAPI2.dll
-a----      13/8/2025  10:55 a. m.         408064 SearchFilterHost.exe
-a----      13/8/2025  10:55 a. m.         480768 SearchFolder.dll
-a----      13/8/2025  10:55 a. m.         815616 SearchIndexer.exe
-a----      13/8/2025  10:55 a. m.         680960 SearchIndexerCore.dll
-a----      13/8/2025  10:55 a. m.         545792 SearchProtocolHost.exe
-a----       28/2/2025  8:24 a. m.          38912 SecEdit.exe
-a----      13/8/2025  10:55 a. m.         529504 sechost.dll
-a----      17/6/2025  10:27 a. m.         342016 secproc.dll
-a----        8/7/2025  4:26 p. m.         339968 secproc_isv.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp_isv.dll
-a----        1/4/2024  3:22 a. m.          20992 secur32.dll
-a----        1/4/2024  3:22 a. m.           5120 security.dll
-a----        1/4/2024  3:22 a. m.           5783 SecurityAndMaintenance.png
-a----        1/4/2024  3:22 a. m.           2613 SecurityAndMaintenance_Alert.png
-a----        1/4/2024  3:22 a. m.           6873 SecurityAndMaintenance_Error.png
-a----       28/2/2025  8:24 a. m.          26312 SecurityCenterBrokerPS.dll
-a----       14/3/2025  7:58 p. m.          19968 SEMgrPS.dll
-a----      13/8/2025  10:55 a. m.         185856 sendmail.dll
-a----        1/4/2024  3:22 a. m.          11776 SensApi.dll
-a----        8/7/2025  4:26 p. m.         321024 SensorsApi.dll
-a----        1/4/2024  3:22 a. m.           2560 SensorsCpl.dll
-a----       14/3/2025  7:58 p. m.          92080 SensorsNativeApi.dll
-a----      13/8/2025  10:55 a. m.         270704 SensorsNativeApi.V2.dll
-a----      13/8/2025  10:55 a. m.         184472 SensorsUtilsV2.dll
-a----        1/4/2024  3:22 a. m.          16384 serialui.dll
-a----        1/4/2024  3:22 a. m.          92746 services.msc
-a----      13/8/2025  10:55 a. m.         749504 ServicingCommon.dll
-a----       28/2/2025  8:24 a. m.          19456 serwvdrv.dll
-a----      13/8/2025  10:55 a. m.         511488 SessEnv.dll
-a----        6/8/2023  8:58 p. m.         528160 SET2D35.tmp
-a----      18/5/2025  10:58 a. m.         113664 sethc.exe
-a----      17/6/2025  10:27 a. m.          34304 SettingSyncDownloadHelper.dll
-a----      17/6/2025  10:27 a. m.          26624 setup16.exe
-a----      13/8/2025  10:55 a. m.        4551960 setupapi.dll
-a----        8/7/2025  4:26 p. m.         144808 setupcl.dll
-a----      13/8/2025  10:55 a. m.         130048 setupcln.dll
-a----      13/8/2025  10:55 a. m.         228864 setupugc.exe
-a----        1/4/2024  3:22 a. m.          48128 setx.exe
-a----        1/4/2024  3:22 a. m.          12280 sfc.dll
-a----      13/8/2025  10:55 a. m.          70144 sfc.exe
-a----        1/4/2024  3:22 a. m.          21176 sfc_os.dll
-a----        8/7/2025  4:26 p. m.         117248 shacct.dll
-a----        8/7/2025  4:26 p. m.          64512 shacctprofile.dll
-a----      13/8/2025  10:55 a. m.         596992 ShareHost.dll
-a----      13/8/2025  10:55 a. m.         837288 SHCore.dll
-a----      13/8/2025  10:55 a. m.         512000 shdocvw.dll
-a----      13/8/2025  10:55 a. m.        6484176 shell32.dll
-a----      13/8/2025  10:55 a. m.         507392 ShellCommonCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.         108032 shellstyle.dll
-a----        1/4/2024  3:22 a. m.           9216 shfolder.dll
-a----        1/4/2024  3:22 a. m.          24064 shgina.dll
-a----        1/4/2024  3:22 a. m.          16740 ShiftJIS.uce
-a----       28/2/2025  8:24 a. m.           6144 shimeng.dll
-a----       28/2/2025  8:24 a. m.          30208 shimgvw.dll
-a----      13/8/2025  10:55 a. m.         342456 shlwapi.dll
-a----        1/4/2024  3:22 a. m.          18944 shpafact.dll
-a----      17/6/2025  10:27 a. m.          47616 shrpubw.exe
-a----        1/4/2024  3:22 a. m.         115712 shsetup.dll
-a----      13/8/2025  10:55 a. m.         227328 shsvcs.dll
-a----        1/4/2024  3:22 a. m.          22016 shunimpl.dll
-a----        1/4/2024  3:22 a. m.          24064 shutdown.exe
-a----        1/4/2024  3:22 a. m.          25600 shutdownext.dll
-a----      17/6/2025  10:27 a. m.         450048 shwebsvc.dll
-a----       28/2/2025  8:24 a. m.          43008 signdrv.dll
-a----        8/7/2025  4:26 p. m.         145920 SimAuth.dll
-a----        8/7/2025  4:26 p. m.          99840 SimCfg.dll
-a----        1/4/2024  3:22 a. m.           8192 simpdata.tlb
-a----       28/2/2025  8:24 a. m.         169376 slc.dll
-a----        8/7/2025  4:26 p. m.          21504 slcext.dll
-a----        1/4/2024  3:22 a. m.         145712 slmgr.vbs
-a----        1/4/2024  3:22 a. m.          81920 slwga.dll
-a----      13/8/2025  10:55 a. m.         671232 SmartcardCredentialProvider.dll
-a----        8/7/2025  4:26 p. m.        4009376 smartscreen.dll
-a----        8/7/2025  4:26 p. m.          63488 smartscreenps.dll
-a----        1/4/2024  3:22 a. m.          89088 SMBHelperClass.dll
-a----      13/8/2025  10:55 a. m.          53144 smphost.dll
-a----       28/2/2025  8:24 a. m.         245424 SndVol.exe
-a----        8/7/2025  4:26 p. m.         222720 SndVolSSO.dll
-a----       28/2/2025  8:24 a. m.          26112 snmpapi.dll
-a----        1/4/2024  3:22 a. m.          93184 socialapis.dll
-a----      13/8/2025  10:55 a. m.         192512 softkbd.dll
-a----        1/4/2024  3:22 a. m.          10752 softpub.dll
-a----        1/4/2024  3:22 a. m.          24064 sort.exe
-a----        1/4/2024  3:22 a. m.          41472 SortServer2003Compat.dll
-a----        1/4/2024  3:22 a. m.          44544 SortWindows61.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows62.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows63.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows64.dll
-a----        1/4/2024  3:22 a. m.          56320 SortWindows6Compat.dll
-a----      18/5/2025  10:57 a. m.         142848 SpatialAudioLicenseSrv.exe
-a----      17/6/2025  10:27 a. m.          95744 spbcd.dll
-a----       28/2/2025  8:24 a. m.          92672 spfileq.dll
-a----        1/4/2024  3:22 a. m.          84480 spinf.dll
-a----        1/4/2024  3:22 a. m.           9728 spnet.dll
-a----        8/7/2025  4:26 p. m.          77312 spopk.dll
-a----       28/2/2025  8:24 a. m.         220160 spp.dll
-a----      13/8/2025  10:55 a. m.         112640 sppc.dll
-a----        8/7/2025  4:26 p. m.         614400 sppcext.dll
-a----      17/6/2025  10:27 a. m.         328704 sppcomapi.dll
-a----        8/7/2025  4:26 p. m.         132096 sppwmi.dll
-a----        1/4/2024  3:22 a. m.          12800 spwinsat.dll
-a----      18/5/2025  10:58 a. m.         430000 spwizeng.dll
-a----       28/2/2025  8:24 a. m.          11776 spwmp.dll
-a----       8/10/2022  6:33 a. m.          26289 SQLServerManager16.msc
-a----      18/5/2025  10:58 a. m.         691712 sqlsrv32.dll
-a----        1/4/2024  3:22 a. m.          94208 sqlsrv32.rll
-a----        1/4/2024  3:22 a. m.         188768 sqlunirl.dll
-a----        1/4/2024  3:22 a. m.          17760 sqlwid.dll
-a----        1/4/2024  3:22 a. m.          43872 sqlwoa.dll
-a----       28/2/2025  8:24 a. m.          44888 sqmapi.dll
-a----      13/8/2025  10:54 a. m.         254976 srchadmin.dll
-a----      17/6/2025  10:27 a. m.          61952 srclient.dll
-a----        1/4/2024  3:22 a. m.          16384 srdelayed.exe
-a----       1/4/2024  12:30 p. m.         279040 srm.dll
-a----       1/4/2024  12:30 p. m.         936448 srmclient.dll
-a----       1/4/2024  12:30 p. m.          90112 srmlib.dll
-a----        1/4/2024  3:22 a. m.          11292 srms-apr-v.dat
-a----        1/4/2024  3:22 a. m.          19485 srms-apr.dat
-a----       28/2/2025  8:24 a. m.         480768 srmscan.dll
-a----       1/4/2024  12:30 p. m.         131584 srmshell.dll
-a----       14/3/2025  7:57 p. m.         201728 srmstormod.dll
-a----       1/4/2024  12:30 p. m.          69632 srmtrace.dll
-a----       1/4/2024  12:30 p. m.          15360 srm_ps.dll
-a----      17/6/2025  10:26 a. m.         156672 srpapi.dll
-a----       1/4/2024  12:30 p. m.          33280 SrpUxNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          50176 srumapi.dll
-a----      13/8/2025  10:55 a. m.         274432 srumsvc.dll
-a----        1/4/2024  3:22 a. m.          82112 srvcli.dll
-a----       28/2/2025  8:24 a. m.          39424 sscore.dll
-a----      17/6/2025  10:26 a. m.         101888 ssdm.dll
-a----      13/8/2025  10:55 a. m.          49152 ssdpapi.dll
-a----        8/7/2025  4:26 p. m.         166896 sspicli.dll
-a----      17/6/2025  10:26 a. m.         119224 SSShim.dll
-a----        1/4/2024  3:22 a. m.          67072 sstpcfg.dll
-a----        1/4/2024  3:22 a. m.          22016 Startupscan.dll
-a----      13/8/2025  10:55 a. m.         679744 StateRepository.Core.dll
-a----        1/4/2024  3:22 a. m.          54784 stclient.dll
-a----        1/4/2024  3:22 a. m.          18432 stdole2.tlb
-a----        1/4/2024  3:22 a. m.           7168 stdole32.tlb
-a----      18/5/2025  10:58 a. m.         252928 sti.dll
-a----      13/8/2025  10:55 a. m.         340480 stobject.dll
-a----        1/4/2024  3:22 a. m.           8960 storage.dll
-a----        1/4/2024  3:22 a. m.          88576 StorageContextHandler.dll
-a----      13/8/2025  10:55 a. m.        2103296 storagewmi.dll
-a----        1/4/2024  3:22 a. m.          22016 storagewmi_passthru.dll
-a----      17/6/2025  10:27 a. m.         143360 stordiag.exe
-a----       28/2/2025  8:24 a. m.          58368 Storprop.dll
-a----      13/8/2025  10:55 a. m.         620352 StructuredQuery.dll
-a----        1/4/2024  3:22 a. m.          93702 SubRange.uce
-a----        1/4/2024  3:22 a. m.          15360 subst.exe
-a----      18/5/2025  10:58 a. m.         140800 sud.dll
-a----       28/2/2025  8:24 a. m.         936368 sudo.exe
-a----      17/6/2025  10:27 a. m.          53320 svchost.exe
-a----       28/2/2025  8:24 a. m.          28672 sxproxy.dll
-a----        1/4/2024  3:22 a. m.         533136 sxs.dll
-a----       28/2/2025  8:24 a. m.          20480 sxshared.dll
-a----        1/4/2024  3:22 a. m.          28672 sxsstore.dll
-a----        1/4/2024  3:22 a. m.          33792 sxstrace.exe
-a----      18/5/2025  10:58 a. m.         407552 SyncCenter.dll
-a----      31/3/2024  12:44 p. m.         494080 SyncController.dll
-a----        1/4/2024  3:22 a. m.          40960 SyncHost.exe
-a----        1/4/2024  3:22 a. m.          13312 SyncHostps.dll
-a----        1/4/2024  3:22 a. m.         356864 SyncInfrastructure.dll
-a----        1/4/2024  3:22 a. m.          17920 SyncInfrastructureps.dll
-a----      31/3/2024  12:47 p. m.          52224 SyncProxy.dll
-a----        1/4/2024  3:22 a. m.          64000 Syncreg.dll
-a----      17/6/2025  10:26 a. m.           2560 SyncRes.dll
-a----      13/8/2025  10:55 a. m.         308224 SyncSettings.dll
-a----       28/2/2025  8:24 a. m.         312320 syncutil.dll
-a----        8/7/2025  4:26 p. m.         121344 sysdm.cpl
-a----      13/8/2025  10:55 a. m.         402432 sysmon.ocx
-a----        1/4/2024  3:22 a. m.           3317 sysprint.sep
-a----        1/4/2024  3:22 a. m.           3666 sysprtj.sep
-a----        1/4/2024  3:22 a. m.          28672 syssetup.dll
-a----      18/5/2025  10:58 a. m.          88576 systemcpl.dll
-a----        1/4/2024  3:22 a. m.          25600 SystemEventsBrokerClient.dll
-a----      17/6/2025  10:27 a. m.          84992 systeminfo.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesAdvanced.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesComputerName.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesDataExecutionPrevention.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesHardware.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesPerformance.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesProtection.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesRemote.exe
-a----      13/8/2025  10:55 a. m.         932248 SystemSettings.DataModel.dll
-a----        1/4/2024  3:22 a. m.          46592 SystemSupportInfo.dll
-a----      18/5/2025  10:57 a. m.          75264 SystemUWPLauncher.exe
-a----        1/4/2024  3:22 a. m.          10240 systray.exe
-a----        1/4/2024  3:22 a. m.         141824 t2embed.dll
-a----        1/4/2024  3:22 a. m.          53760 takeown.exe
-a----      13/8/2025  10:55 a. m.         866304 tapi3.dll
-a----      13/8/2025  10:55 a. m.         202240 tapi32.dll
-a----        1/4/2024  3:22 a. m.          62896 TapiMigPlugin.dll
-a----      17/6/2025  10:27 a. m.          10752 tapiperf.dll
-a----      13/8/2025  10:55 a. m.         276992 tapisrv.dll
-a----        1/4/2024  3:22 a. m.          10240 TapiSysprep.dll
-a----      17/6/2025  10:27 a. m.           2560 tapiui.dll
-a----        1/4/2024  3:22 a. m.          13312 TapiUnattend.exe
-a----      13/8/2025  10:54 a. m.          47104 tar.exe
-a----       28/2/2025  8:24 a. m.         294912 TaskApis.dll
-a----      17/6/2025  10:27 a. m.         355328 taskcomp.dll
-a----        1/4/2024  3:22 a. m.          76288 taskkill.exe
-a----        1/4/2024  3:22 a. m.          82432 tasklist.exe
-a----      13/8/2025  10:55 a. m.         764928 TaskManagerDataLayer.dll
-a----      13/8/2025  10:55 a. m.        4542104 Taskmgr.exe
-a----       28/2/2025  8:24 a. m.         531016 taskschd.dll
-a----        1/4/2024  3:22 a. m.         145059 taskschd.msc
-a----        1/4/2024  3:22 a. m.          33280 TaskSchdPS.dll
-a----      18/5/2025  10:58 a. m.          61440 tbauth.dll
-a----      13/8/2025  10:55 a. m.          78088 tbs.dll
-a----        1/4/2024  3:22 a. m.          14848 tcmsetup.exe
-a----      18/5/2025  10:58 a. m.           1760 tcpbidi.xml
-a----      13/8/2025  10:55 a. m.         246784 tcpipcfg.dll
-a----        1/4/2024  3:22 a. m.          32768 tcpmib.dll
-a----      13/8/2025  10:55 a. m.         114176 tcpmonui.dll
-a----       28/2/2025  8:24 a. m.          10752 TCPSVCS.EXE
-a----        1/4/2024  3:22 a. m.          75776 tdc.ocx
-a----       28/2/2025  8:23 a. m.         359424 tdh.dll
-a----      13/8/2025  10:55 a. m.         508416 tdhres.dll
-a----        1/4/2024  2:21 a. m.         261248 TEEManagement.dll
-a----      17/6/2025  10:27 a. m.         107520 telephon.cpl
-a----       28/2/2025  8:24 a. m.          82432 TempSignedLicenseExchangeTask.dll
-a----        8/7/2025  4:27 p. m.          86944 TenantRestrictionsPlugin.dll
-a----        1/4/2024  3:22 a. m.         367616 termmgr.dll
-a----      18/5/2025  10:57 a. m.          68608 tetheringclient.dll
-a----      13/8/2025  10:55 a. m.        1086776 TextInputFramework.dll
-a----      13/8/2025  10:55 a. m.         445952 TextInputMethodFormatter.dll
-a----      17/6/2025  10:26 a. m.         675664 TextShaping.dll
-a----      17/6/2025  10:27 a. m.         427520 themecpl.dll
-a----      13/8/2025  10:55 a. m.         430080 themeui.dll
-a----        1/4/2024  3:22 a. m.          58368 threadpoolwinrt.dll
-a----      18/5/2025  10:58 a. m.         332728 thumbcache.dll
-a----        1/4/2024  3:22 a. m.          51200 ThumbnailExtractionHost.exe
-a----      13/8/2025  10:55 a. m.         503296 TileDataRepository.dll
-a----      17/6/2025  10:27 a. m.         182272 timedate.cpl
-a----        1/4/2024  3:22 a. m.           9728 TimeDateMUICallback.dll
-a----        1/4/2024  3:22 a. m.          26112 timeout.exe
-a----      17/6/2025  10:27 a. m.          33792 tlscsp.dll
-a----        1/4/2024  3:22 a. m.          41984 tokenbinding.dll
-a----        8/7/2025  4:26 p. m.        1272320 TokenBroker.dll
-a----       28/2/2025  8:24 a. m.          41472 TokenBrokerCookies.exe
-a----      17/6/2025  10:27 a. m.          60416 TokenBrokerUI.dll
-a----        1/4/2024  3:22 a. m.         144862 tpm.msc
-a----      13/8/2025  10:55 a. m.           3584 TpmCertResources.dll
-a----        1/4/2024  3:22 a. m.          42496 tpmcompc.dll
-a----      13/8/2025  10:55 a. m.        1295360 TpmCoreProvisioning.dll
-a----        1/4/2024  3:22 a. m.          61952 TpmInit.exe
-a----      13/8/2025  10:55 a. m.         324096 TpmTool.exe
-a----      13/8/2025  10:55 a. m.        2916864 tquery.dll
-a----       28/2/2025  8:24 a. m.         363008 tracerpt.exe
-a----       28/2/2025  8:24 a. m.          15360 TRACERT.EXE
-a----        1/4/2024  3:22 a. m.          36352 traffic.dll
-a----        1/4/2024  3:22 a. m.          17920 tree.com
-a----        1/4/2024  3:22 a. m.          94720 TrustedSignalCredProv.dll
-a----        1/4/2024  3:22 a. m.          16384 tsbyuv.dll
-a----        8/7/2025  4:26 p. m.          56320 tsgqec.dll
-a----        1/4/2024  3:22 a. m.         368880 tsmf.dll
-a----        8/7/2025  4:26 p. m.         119296 TSpkg.dll
-a----        1/4/2024  3:22 a. m.          58368 TSTheme.exe
-a----      17/6/2025  10:27 a. m.         937472 TSWorkspace.dll
-a----      18/5/2025  10:58 a. m.         249424 ttdinject.exe
-a----      18/5/2025  10:58 a. m.          42800 ttdloader.dll
-a----      18/5/2025  10:58 a. m.          55728 ttdplm.dll
-a----      18/5/2025  10:58 a. m.         699816 ttdrecord.dll
-a----      18/5/2025  10:58 a. m.        1195656 ttdrecordcpu.dll
-a----        8/7/2025  4:26 p. m.         271360 TtlsAuth.dll
-a----        8/7/2025  4:26 p. m.         144896 TtlsCfg.dll
-a----       28/2/2025  8:23 a. m.         133632 TtlsExt.dll
-a----      18/5/2025  10:58 a. m.         113040 tttracer.exe
-a----       28/2/2025  8:24 a. m.          48128 tvratings.dll
-a----      13/8/2025  10:55 a. m.         194560 twext.dll
-a----      13/8/2025  10:55 a. m.        1943072 twinapi.appcore.dll
-a----        8/7/2025  4:26 p. m.         589824 twinapi.dll
-a----      13/8/2025  10:55 a. m.         670720 twinui.appcore.dll
-a----      13/8/2025  10:55 a. m.        4358656 twinui.dll
-a----       28/2/2025  8:24 a. m.          97280 txflog.dll
-a----        1/4/2024  3:22 a. m.          12288 txfw32.dll
-a----        1/4/2024  3:22 a. m.           8960 typelib.dll
-a----       28/2/2025  8:24 a. m.          50688 typeperf.exe
-a----        8/7/2025  4:26 p. m.         154112 tzautoupdate.dll
-a----       14/3/2025  7:58 p. m.           2560 tzres.dll
-a----        1/4/2024  3:22 a. m.          33792 tzutil.exe
-a----      13/8/2025  10:55 a. m.        1114152 ucrtbase.dll
-a----        1/4/2024  3:22 a. m.         729000 ucrtbase_clr0400.dll
-a----      13/8/2025  10:55 a. m.          59392 udhisapi.dll
-a----        1/4/2024  3:22 a. m.           3420 UevCustomActionTypes.tlb
-a----       28/2/2025  8:23 a. m.          96768 uexfat.dll
-a----       28/2/2025  8:23 a. m.         124416 ufat.dll
-a----      13/8/2025  10:55 a. m.         759808 UiaManager.dll
-a----        1/4/2024  3:22 a. m.         237568 UIAnimation.dll
-a----      13/8/2025  10:55 a. m.        3429376 UIAutomationCore.dll
-a----        1/4/2024  3:22 a. m.          34816 uicom.dll
-a----      17/6/2025  10:27 a. m.          10240 UIManagerBrokerps.dll
-a----      13/8/2025  10:55 a. m.         394752 uireng.dll
-a----        1/4/2024  3:22 a. m.        3474944 UIRibbon.dll
-a----        1/4/2024  3:22 a. m.         154032 ulib.dll
-a----        1/4/2024  3:22 a. m.          17408 umdmxfrm.dll
-a----       28/2/2025  8:24 a. m.          51608 umpdc.dll
-a----      18/5/2025  10:57 a. m.          84992 unenrollhook.dll
-a----       28/2/2025  8:24 a. m.         256512 unimdm.tsp
-a----        1/4/2024  3:22 a. m.          63488 unimdmat.dll
-a----       28/2/2025  8:24 a. m.          18432 uniplat.dll
-a----      18/5/2025  10:58 a. m.         931840 Unistore.dll
-a----       28/2/2025  8:24 a. m.          50688 unlodctr.exe
-a----       28/2/2025  8:24 a. m.         204800 unregmp2.exe
-a----        1/4/2024  3:22 a. m.         553472 untfs.dll
-a----      17/6/2025  10:26 a. m.         431560 UpdateCompression.dll
-a----      13/8/2025  10:55 a. m.         354816 upnp.dll
-a----      13/8/2025  10:55 a. m.          36352 upnpcont.exe
-a----      13/8/2025  10:55 a. m.         385536 upnphost.dll
-a----      13/8/2025  10:55 a. m.        1169408 uReFS.dll
-a----       28/2/2025  8:24 a. m.         453120 uReFSv1.dll
-a----        1/4/2024  3:22 a. m.          25088 ureg.dll
-a----        1/4/2024  3:22 a. m.         310784 url.dll
-a----      13/8/2025  10:55 a. m.        1706496 urlmon.dll
-a----        8/7/2025  4:26 p. m.          93696 usbceip.dll
-a----       28/2/2025  8:24 a. m.          12288 usbperf.dll
-a----        1/4/2024  3:22 a. m.          76800 usbui.dll
-a----      17/6/2025  10:27 a. m.           4608 user.exe
-a----      13/8/2025  10:55 a. m.        1850656 user32.dll
-a----        1/4/2024  3:22 a. m.          44320 UserAccountBroker.exe
-a----      13/8/2025  10:55 a. m.         127488 UserAccountControlSettings.dll
-a----      18/5/2025  10:58 a. m.         123904 UserAccountControlSettings.exe
-a----      13/8/2025  10:55 a. m.         171520 useractivitybroker.dll
-a----      13/8/2025  10:55 a. m.         607232 usercpl.dll
-a----       28/2/2025  8:24 a. m.           8192 UserDataAccessRes.dll
-a----       28/2/2025  8:24 a. m.         281600 UserDataAccountApis.dll
-a----       28/2/2025  8:24 a. m.          37376 UserDataLanguageUtil.dll
-a----       28/2/2025  8:24 a. m.          52736 UserDataPlatformHelperUtil.dll
-a----      18/5/2025  10:58 a. m.          97280 UserDataTimeUtil.dll
-a----       28/2/2025  8:24 a. m.          37888 UserDataTypeHelperUtil.dll
-a----      17/6/2025  10:27 a. m.         152576 UserDeviceRegistration.dll
-a----      17/6/2025  10:27 a. m.         262144 UserDeviceRegistration.Ngc.dll
-a----       28/2/2025  8:24 a. m.         121440 userenv.dll
-a----        8/7/2025  4:26 p. m.         110080 userinit.exe
-a----        1/4/2024  3:22 a. m.          37376 userinitext.dll
-a----      18/5/2025  10:57 a. m.          64000 UserLanguageProfileCallback.dll
-a----       28/2/2025  8:24 a. m.          63080 usermgrcli.dll
-a----      18/5/2025  10:57 a. m.         257024 UserMgrProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 usk.rs
-a----      13/8/2025  10:55 a. m.          98304 usoapi.dll
-a----        1/4/2024  3:22 a. m.          78336 usp10.dll
-a----        1/4/2024  3:22 a. m.          41472 ustprov.dll
-a----       28/2/2025  8:24 a. m.          31664 utcapi.dll
-a----        1/4/2024  3:22 a. m.          42824 utildll.dll
-a----      13/8/2025  10:55 a. m.         279040 Utilman.exe
-a----        1/4/2024  3:22 a. m.         143360 uudf.dll
-a----      13/8/2025  10:55 a. m.         116224 UXInit.dll
-a----       28/2/2025  8:24 a. m.         122296 uxlib.dll
-a----       28/2/2025  8:24 a. m.          12744 uxlibres.dll
-a----      13/8/2025  10:55 a. m.         518144 uxtheme.dll
-a----       14/3/2025  7:58 p. m.         261120 Vault.dll
-a----       28/2/2025  8:23 a. m.         218624 vaultcli.dll
-a----        1/4/2024  3:22 a. m.          30749 vbajet32.dll
-a----        1/4/2024  3:22 a. m.         162736 VBICodec.ax
-a----        1/4/2024  3:22 a. m.          51616 vbisurf.ax
-a----      13/8/2025  10:55 a. m.         569856 vbscript.dll
-a----       11/6/2025  5:25 a. m.         383616 vcamp140.dll
-a----      20/10/2024  3:58 p. m.         762424 vcamp140d.dll
-a----       28/2/2025  8:24 a. m.         147968 VCardParser.dll
-a----       26/7/2012  6:08 p. m.         251864 vccorlib110.dll
-a----       5/10/2013  1:38 a. m.         247984 vccorlib120.dll
-a----       11/6/2025  5:25 a. m.         287360 vccorlib140.dll
-a----      20/10/2024  3:58 p. m.        1278520 vccorlib140d.dll
-a----       11/6/2025  5:25 a. m.         163488 vcomp140.dll
-a----      20/10/2024  3:58 p. m.         171576 vcomp140d.dll
-a----       11/6/2025  5:25 a. m.          91216 vcruntime140.dll
-a----      20/10/2024  3:58 p. m.         116280 vcruntime140d.dll
-a----        1/4/2024  3:22 a. m.          79776 vcruntime140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          36000 vcruntime140_threads.dll
-a----        1/4/2024  3:22 a. m.          18432 vdmdbg.dll
-a----       28/2/2025  8:23 a. m.          36864 vds_ps.dll
-a----        1/4/2024  3:22 a. m.          12288 verclsid.exe
-a----       28/2/2025  8:24 a. m.         352704 verifier.dll
-a----        1/4/2024  3:22 a. m.         159232 verifiergui.exe
-a----        1/4/2024  3:22 a. m.          28976 version.dll
-a----       28/2/2025  8:24 a. m.          60416 vfwwdm32.dll
-a----        1/4/2024  3:22 a. m.          41792 vidcap.ax
-a----        8/7/2025  4:26 p. m.         104840 VIDRESZR.DLL
-a----       28/2/2025  8:24 a. m.          63792 virtdisk.dll
-a----      17/6/2025  10:26 a. m.          94208 VirtualSurroundApo.dll
-a----        1/4/2024  3:22 a. m.          79360 VoiceActivationManager.dll
-a----      17/6/2025  10:27 a. m.         161792 VoipRT.dll
-a----        1/4/2024  3:22 a. m.          44544 vpnikeapi.dll
-a----      18/5/2025  10:58 a. m.          11264 VscMgrPS.dll
-a----       14/3/2025  7:58 p. m.        1191424 vssapi.dll
-a----       28/2/2025  8:24 a. m.          60416 vsstrace.dll
-a----        1/4/2024  3:22 a. m.          24576 vss_ps.dll
-a----        1/4/2024  6:56 p. m.        1305104 vulkan-1-999-0-0-0.dll
-a----       17/6/2025  4:11 p. m.        1240024 vulkan-1.dll
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo-1-999-0-0-0.exe
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo.exe
-a----      17/6/2025  10:27 a. m.         222720 w32tm.exe
-a----        1/4/2024  3:22 a. m.          29184 w32topl.dll
-a----        1/4/2024  3:22 a. m.          61440 WABSyncProvider.dll
-a----        1/4/2024  3:22 a. m.          33792 waitfor.exe
-a----        8/7/2025  4:26 p. m.          33792 WalletBackgroundServiceProxy.dll
-a----        1/4/2024  3:22 a. m.          32256 WalletProxy.dll
-a----       28/2/2025  8:24 a. m.         227840 wavemsp.dll
-a----        1/4/2024  3:22 a. m.         399360 wbemcomn.dll
-a----      18/5/2025  10:58 a. m.         133632 wcmapi.dll
-a----       28/2/2025  8:24 a. m.         117248 WcnApi.dll
-a----      13/8/2025  10:55 a. m.         302080 wcnwiz.dll
-a----        8/7/2025  4:26 p. m.         664576 wdc.dll
-a----      13/8/2025  10:55 a. m.          84480 wdi.dll
-a----      13/8/2025  10:55 a. m.         261120 wdigest.dll
-a----       28/2/2025  8:23 a. m.         223232 wdmaud.drv
-a----        1/4/2024  3:22 a. m.         213296 wdscore.dll
-a----        1/4/2024  3:22 a. m.           4608 WEB.rs
-a----      13/8/2025  10:55 a. m.        1568768 webauthn.dll
-a----      18/5/2025  10:58 a. m.         837120 WebcamUi.dll
-a----        1/4/2024  3:22 a. m.         240640 webcheck.dll
-a----        1/4/2024  3:22 a. m.         194048 WebClnt.dll
-a----      13/8/2025  10:55 a. m.         599656 webio.dll
-a----        8/7/2025  4:26 p. m.         874496 webplatstorageserver.dll
-a----      13/8/2025  10:55 a. m.        1033064 webservices.dll
-a----      18/5/2025  10:58 a. m.          38400 Websocket.dll
-a----        1/4/2024  3:22 a. m.          59904 wecapi.dll
-a----        1/4/2024  3:22 a. m.          84992 wecutil.exe
-a----      13/8/2025  10:55 a. m.         832112 wer.dll
-a----      13/8/2025  10:55 a. m.          41984 werdiagcontroller.dll
-a----      13/8/2025  10:55 a. m.          27904 WerEnc.dll
-a----      13/8/2025  10:55 a. m.         188000 weretw.dll
-a----      13/8/2025  10:55 a. m.         548768 WerFault.exe
-a----      13/8/2025  10:55 a. m.         175160 WerFaultSecure.exe
-a----      13/8/2025  10:55 a. m.         250240 wermgr.exe
-a----       28/2/2025  8:24 a. m.         196096 werui.dll
-a----      18/5/2025  10:57 a. m.         261424 wevtapi.dll
-a----       28/2/2025  8:24 a. m.          81920 wevtfwd.dll
-a----       28/2/2025  8:23 a. m.         205824 wevtutil.exe
-a----      13/8/2025  10:55 a. m.         142336 wextract.exe
-a----        1/4/2024  3:22 a. m.         115109 WF.msc
-a----       28/2/2025  8:24 a. m.          23040 wfapigp.dll
-a----       28/2/2025  8:24 a. m.          35328 wfdprov.dll
-a----       28/2/2025  8:24 a. m.          69632 WfHC.dll
-a----        1/4/2024  3:22 a. m.          34304 where.exe
-a----       28/2/2025  8:23 a. m.          37752 whhelper.dll
-a----       28/2/2025  8:24 a. m.          64000 whoami.exe
-a----       28/2/2025  8:24 a. m.          84992 wiaacmgr.exe
-a----       28/2/2025  8:24 a. m.         701952 wiaaut.dll
-a----        1/4/2024  3:22 a. m.         166912 wiadefui.dll
-a----        1/4/2024  3:22 a. m.         150528 wiadss.dll
-a----        1/4/2024  3:22 a. m.          90624 wiascanprofiles.dll
-a----       28/2/2025  8:24 a. m.          69120 wiashext.dll
-a----       28/2/2025  8:24 a. m.          15360 wiatrace.dll
-a----      18/5/2025  10:58 a. m.         327168 WiFiDisplay.dll
-a----        1/4/2024  3:22 a. m.           2428 WimBootCompress.ini
-a----      13/8/2025  10:55 a. m.         682880 wimgapi.dll
-a----      13/8/2025  10:55 a. m.         105896 win32u.dll
-a----      13/8/2025  10:55 a. m.         193536 winbio.dll
-a----      17/6/2025  10:27 a. m.          68096 winbioext.dll
-a----      18/5/2025  10:57 a. m.         186576 winbrand.dll
-a----      18/5/2025  10:57 a. m.         319488 wincorlib.dll
-a----      18/5/2025  10:57 a. m.          59904 wincredprovider.dll
-a----        8/7/2025  4:26 p. m.         200704 wincredui.dll
-a----      18/5/2025  10:57 a. m.        1290832 WindowManagementAPI.dll
-a----      18/5/2025  10:57 a. m.         607232 Windows.AccountsControl.dll
-a----        1/4/2024  3:22 a. m.        1045432 Windows.AI.MachineLearning.dll
-a----        1/4/2024  3:22 a. m.          92672 Windows.AI.MachineLearning.Preview.dll
-a----       28/2/2025  8:24 a. m.         107520 Windows.ApplicationModel.Background.SystemEventsBroker.dll
-a----        1/4/2024  3:22 a. m.          30720 Windows.ApplicationModel.Background.TimeBroker.dll
-a----       28/2/2025  8:24 a. m.        1006592 Windows.ApplicationModel.ConversationalAgent.dll
-a----       28/2/2025  8:24 a. m.          30720 windows.applicationmodel.conversationalagent.internal.proxystub.dll
-a----       28/2/2025  8:24 a. m.          51712 windows.applicationmodel.conversationalagent.proxystub.dll
-a----       28/2/2025  8:23 a. m.         142848 Windows.ApplicationModel.Core.dll
-a----        8/7/2025  4:26 p. m.         600240 windows.applicationmodel.datatransfer.dll
-a----      13/8/2025  10:55 a. m.         714336 Windows.ApplicationModel.dll
-a----      18/5/2025  10:57 a. m.         379392 Windows.ApplicationModel.LockScreen.dll
-a----      13/8/2025  10:55 a. m.        1985936 Windows.ApplicationModel.Store.dll
-a----       28/2/2025  8:24 a. m.          44032 Windows.ApplicationModel.Store.Preview.DOSettings.dll
-a----      18/5/2025  10:58 a. m.         246272 Windows.ApplicationModel.Store.TestingFramework.dll
-a----        8/7/2025  4:26 p. m.         395264 Windows.ApplicationModel.Wallet.dll
-a----      13/8/2025  10:55 a. m.        5634560 Windows.Data.Pdf.dll
-a----      18/5/2025  10:57 a. m.          61440 Windows.Devices.Background.dll
-a----       28/2/2025  8:24 a. m.          11776 Windows.Devices.Background.ps.dll
-a----      13/8/2025  10:55 a. m.        1572352 Windows.Devices.Bluetooth.dll
-a----      18/5/2025  10:57 a. m.          79872 Windows.Devices.Custom.dll
-a----       28/2/2025  8:24 a. m.          12288 Windows.Devices.Custom.ps.dll
-a----      17/6/2025  10:26 a. m.         587904 Windows.Devices.Enumeration.dll
-a----        1/4/2024  3:22 a. m.         118784 Windows.Devices.Haptics.dll
-a----      13/8/2025  10:55 a. m.         205824 Windows.Devices.HumanInterfaceDevice.dll
-a----      13/8/2025  10:55 a. m.         488448 Windows.Devices.Lights.dll
-a----      17/6/2025  10:26 a. m.         318464 Windows.Devices.LowLevel.dll
-a----      17/6/2025  10:26 a. m.         316416 Windows.Devices.Midi.dll
-a----      13/8/2025  10:55 a. m.        2132992 Windows.Devices.Perception.dll
-a----      18/5/2025  10:57 a. m.         337408 Windows.Devices.Picker.dll
-a----      17/6/2025  10:26 a. m.        1197056 Windows.Devices.PointOfService.dll
-a----      17/6/2025  10:26 a. m.          53760 Windows.Devices.Portable.dll
-a----       14/3/2025  7:57 p. m.          65536 Windows.Devices.Printers.dll
-a----        1/4/2024  3:22 a. m.          36864 Windows.Devices.Printers.Extensions.dll
-a----       28/2/2025  8:24 a. m.         164352 Windows.Devices.Radios.dll
-a----        1/4/2024  3:22 a. m.         153600 Windows.Devices.Scanners.dll
-a----      13/8/2025  10:55 a. m.        1176120 Windows.Devices.Sensors.dll
-a----      17/6/2025  10:26 a. m.         110080 Windows.Devices.SerialCommunication.dll
-a----      13/8/2025  10:55 a. m.         505856 Windows.Devices.SmartCards.dll
-a----       14/3/2025  7:57 p. m.         389120 Windows.Devices.SmartCards.Phone.dll
-a----      13/8/2025  10:55 a. m.         220672 Windows.Devices.Usb.dll
-a----      18/5/2025  10:57 a. m.         272384 Windows.Devices.WiFi.dll
-a----      17/6/2025  10:26 a. m.         352256 Windows.Devices.WiFiDirect.dll
-a----        8/7/2025  4:26 p. m.         248832 Windows.Energy.dll
-a----      13/8/2025  10:55 a. m.         599040 Windows.FileExplorer.Common.dll
-a----      13/8/2025  10:55 a. m.         642560 Windows.Gaming.Input.dll
-a----      18/5/2025  10:58 a. m.         278528 Windows.Gaming.Preview.dll
-a----        1/4/2024  3:22 a. m.          69632 Windows.Gaming.UI.GameBar.dll
-a----      17/6/2025  10:27 a. m.         274944 Windows.Gaming.XboxLive.Storage.dll
-a----      13/8/2025  10:55 a. m.        1312768 Windows.Globalization.dll
-a----        1/4/2024  3:22 a. m.          50688 Windows.Globalization.Fontgroups.dll
-a----       28/2/2025  8:24 a. m.         678912 Windows.Globalization.PhoneNumberFormatting.dll
-a----      13/8/2025  10:55 a. m.         167872 Windows.Graphics.Display.BrightnessOverride.dll
-a----        8/7/2025  4:26 p. m.         361632 Windows.Graphics.Display.DisplayEnhancementOverride.dll
-a----       28/2/2025  8:24 a. m.         511968 Windows.Graphics.dll
-a----      18/5/2025  10:58 a. m.        1228288 Windows.Graphics.Printing.3D.dll
-a----      13/8/2025  10:55 a. m.         646656 Windows.Graphics.Printing.dll
-a----        8/7/2025  4:26 p. m.          79872 Windows.Graphics.Printing.ProtectedPrint.dll
-a----      13/8/2025  10:55 a. m.        1315840 Windows.Graphics.Printing.Workflow.dll
-a----      13/8/2025  10:55 a. m.          12800 Windows.Graphics.Printing.Workflow.Native.dll
-a----      13/8/2025  10:55 a. m.         467456 Windows.Internal.Devices.Bluetooth.dll
-a----        8/7/2025  4:26 p. m.         258048 Windows.Internal.Devices.Sensors.dll
-a----      13/8/2025  10:55 a. m.         359424 Windows.Internal.Graphics.Display.DisplayColorManagement.dll
-a----        1/4/2024  3:22 a. m.         159232 Windows.Internal.Graphics.Display.DisplayEnhancementManagement.dll
-a----      13/8/2025  10:55 a. m.         959488 Windows.Internal.Management.dll
-a----        1/4/2024  3:22 a. m.          43008 Windows.Internal.SecurityMitigationsBroker.dll
-a----      18/5/2025  10:57 a. m.          67584 windows.internal.shellcommon.AccountsControlExperience.dll
-a----        1/4/2024  3:22 a. m.          57344 windows.internal.shellcommon.AppResolverModal.dll
-a----        1/4/2024  3:22 a. m.          37888 Windows.Internal.ShellCommon.PrintExperience.dll
-a----       28/2/2025  8:23 a. m.          54784 windows.internal.shellcommon.TokenBrokerModal.dll
-a----      13/8/2025  10:55 a. m.         413184 Windows.Internal.UI.Dialogs.dll
-a----      13/8/2025  10:55 a. m.          82432 Windows.Internal.UI.Logon.ProxyStub.dll
-a----      17/6/2025  10:27 a. m.         338944 Windows.Internal.UI.Shell.WindowTabManager.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.Management.EnrollmentStatusTracking.ConfigProvider.dll
-a----      18/5/2025  10:58 a. m.         280064 Windows.Management.InprocObjects.dll
-a----      18/5/2025  10:58 a. m.         106496 Windows.Management.ModernDeployment.ConfigProviders.dll
-a----      18/5/2025  10:58 a. m.        1172992 Windows.Management.Service.dll
-a----      18/5/2025  10:58 a. m.         144304 Windows.Management.Workplace.dll
-a----        1/4/2024  3:22 a. m.          28672 Windows.Management.Workplace.WorkplaceSettings.dll
-a----        8/7/2025  4:26 p. m.         953856 Windows.Media.Audio.dll
-a----      13/8/2025  10:55 a. m.         755712 Windows.Media.BackgroundMediaPlayback.dll
-a----        1/4/2024  3:22 a. m.          15360 Windows.Media.BackgroundPlayback.exe
-a----      13/8/2025  10:55 a. m.         598160 Windows.Media.Devices.dll
-a----      13/8/2025  10:55 a. m.        5270464 Windows.Media.dll
-a----      17/6/2025  10:26 a. m.        1024000 Windows.Media.Editing.dll
-a----        8/7/2025  4:27 p. m.        1235456 Windows.Media.FaceAnalysis.dll
-a----        8/7/2025  4:26 p. m.         506880 Windows.Media.Import.dll
-a----      13/8/2025  10:55 a. m.         485560 Windows.Media.MediaControl.dll
-a----       28/2/2025  8:24 a. m.         701440 Windows.Media.Ocr.dll
-a----      13/8/2025  10:55 a. m.         753664 Windows.Media.Playback.BackgroundMediaPlayer.dll
-a----      13/8/2025  10:55 a. m.         736768 Windows.Media.Playback.MediaPlayer.dll
-a----        1/4/2024  3:22 a. m.          37376 Windows.Media.Playback.ProxyStub.dll
-a----      13/8/2025  10:55 a. m.        8044640 Windows.Media.Protection.PlayReady.dll
-a----      13/8/2025  10:55 a. m.        1332624 Windows.Media.Speech.dll
-a----        8/7/2025  4:26 p. m.         875520 Windows.Media.Streaming.dll
-a----       1/4/2024  12:30 p. m.          79360 Windows.Media.Streaming.ps.dll
-a----      18/5/2025  10:58 a. m.          84480 Windows.Networking.BackgroundTransfer.BackgroundManagerPolicy.dll
-a----      18/5/2025  10:58 a. m.         887296 Windows.Networking.BackgroundTransfer.dll
-a----      13/8/2025  10:55 a. m.         593920 Windows.Networking.Connectivity.dll
-a----      18/5/2025  10:58 a. m.         690176 Windows.Networking.dll
-a----      13/8/2025  10:55 a. m.         142336 Windows.Networking.HostName.dll
-a----       28/2/2025  8:24 a. m.         292352 Windows.Networking.NetworkOperators.ESim.dll
-a----       28/2/2025  8:23 a. m.         115200 Windows.Networking.NetworkOperators.HotspotAuthentication.dll
-a----        1/4/2024  3:22 a. m.         328192 Windows.Networking.Proximity.dll
-a----        1/4/2024  3:22 a. m.          82432 Windows.Networking.ServiceDiscovery.Dnssd.dll
-a----        8/7/2025  4:26 p. m.         109568 Windows.Networking.Sockets.PushEnabledApplication.dll
-a----      13/8/2025  10:55 a. m.         880640 Windows.Networking.Vpn.dll
-a----        1/4/2024  3:22 a. m.          27648 Windows.Networking.XboxLive.ProxyStub.dll
-a----      18/5/2025  10:58 a. m.         376320 Windows.Payments.dll
-a----       28/2/2025  8:24 a. m.         490208 Windows.Perception.Stub.dll
-a----      18/5/2025  10:58 a. m.         181248 Windows.Security.Authentication.Identity.Provider.dll
-a----        8/7/2025  4:26 p. m.         699904 Windows.Security.Authentication.OnlineId.dll
-a----        8/7/2025  4:26 p. m.         970752 Windows.Security.Authentication.Web.Core.dll
-a----       28/2/2025  8:23 a. m.          88896 Windows.Security.Credentials.UI.CredentialPicker.dll
-a----       28/2/2025  8:23 a. m.         111616 Windows.Security.Credentials.UI.UserConsentVerifier.dll
-a----        1/4/2024  3:22 a. m.          84896 Windows.Security.Integrity.dll
-a----      13/8/2025  10:55 a. m.         812928 Windows.Services.TargetedContent.dll
-a----       28/2/2025  8:24 a. m.          96608 Windows.Shell.ServiceHostBuilder.dll
-a----      13/8/2025  10:55 a. m.        4730144 Windows.StateRepository.dll
-a----      13/8/2025  10:55 a. m.         116128 Windows.StateRepositoryBroker.dll
-a----      13/8/2025  10:55 a. m.         250600 Windows.StateRepositoryClient.dll
-a----      13/8/2025  10:55 a. m.          75992 Windows.StateRepositoryCore.dll
-a----      13/8/2025  10:55 a. m.         316632 Windows.StateRepositoryPS.dll
-a----      13/8/2025  10:55 a. m.         339456 Windows.StateRepositoryUpgrade.dll
-a----      13/8/2025  10:55 a. m.         298624 Windows.Storage.ApplicationData.dll
-a----        1/4/2024  3:22 a. m.         144384 Windows.Storage.Compression.dll
-a----      13/8/2025  10:55 a. m.        7225392 windows.storage.dll
-a----        8/7/2025  4:26 p. m.         184448 Windows.Storage.OneCore.dll
-a----      13/8/2025  10:55 a. m.        1040384 Windows.Storage.Search.dll
-a----      17/6/2025  10:27 a. m.         287232 Windows.System.Diagnostics.dll
-a----        1/4/2024  3:22 a. m.          46592 Windows.System.Diagnostics.Telemetry.PlatformTelemetryClient.dll
-a----        1/4/2024  3:22 a. m.          60416 Windows.System.Diagnostics.TraceReporting.PlatformDiagnosticActions.d
                                                  ll
-a----      13/8/2025  10:55 a. m.        1232904 Windows.System.Launcher.dll
-a----      17/6/2025  10:26 a. m.         175696 Windows.System.Profile.HardwareId.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.System.Profile.PlatformDiagnosticsAndUsageDataSettings.dll
-a----       28/2/2025  8:24 a. m.         134656 Windows.System.Profile.RetailInfo.dll
-a----        1/4/2024  3:22 a. m.          48640 Windows.System.Profile.SystemId.dll
-a----      18/5/2025  10:58 a. m.          44544 Windows.System.Profile.SystemManufacturers.dll
-a----        1/4/2024  3:22 a. m.          17920 Windows.System.RemoteDesktop.dll
-a----      17/6/2025  10:27 a. m.         225792 Windows.System.SystemManagement.dll
-a----        1/4/2024  3:22 a. m.          73728 Windows.System.UserDeviceAssociation.dll
-a----      18/5/2025  10:58 a. m.          70656 Windows.System.UserProfile.DiagnosticsSettings.dll
-a----      13/8/2025  10:54 a. m.         291328 Windows.UI.Accessibility.dll
-a----      13/8/2025  10:55 a. m.        1121280 Windows.UI.Core.TextInput.dll
-a----      13/8/2025  10:55 a. m.        5171200 Windows.UI.Cred.dll
-a----      13/8/2025  10:55 a. m.         334336 Windows.UI.CredDialogController.dll
-a----      13/8/2025  10:55 a. m.        1110488 Windows.UI.dll
-a----      13/8/2025  10:55 a. m.        1232384 Windows.UI.FileExplorer.dll
-a----      13/8/2025  10:55 a. m.        1120256 Windows.UI.Immersive.dll
-a----        1/4/2024  3:22 a. m.        3642368 Windows.UI.Input.Inking.Analysis.dll
-a----      13/8/2025  10:55 a. m.        1435136 Windows.UI.Input.Inking.dll
-a----      18/5/2025  10:58 a. m.         749056 Windows.UI.Search.dll
-a----      17/6/2025  10:27 a. m.        3509760 Windows.UI.Xaml.Controls.dll
-a----      13/8/2025  10:55 a. m.       14861824 Windows.UI.Xaml.dll
-a----       14/3/2025  7:58 p. m.         775680 Windows.UI.Xaml.InkControls.dll
-a----        8/7/2025  4:26 p. m.        1232896 Windows.UI.Xaml.Maps.dll
-a----        8/7/2025  4:26 p. m.         965120 Windows.UI.Xaml.Phone.dll
-a----      13/8/2025  10:55 a. m.         210944 Windows.UI.XamlHost.dll
-a----       28/2/2025  8:24 a. m.          56320 Windows.WARP.JITService.exe
-a----       28/2/2025  8:24 a. m.         161792 Windows.Web.Diagnostics.dll
-a----       28/2/2025  8:23 a. m.         475648 Windows.Web.dll
-a----        8/7/2025  4:26 p. m.         952832 Windows.Web.Http.dll
-a----      13/8/2025  10:55 a. m.        2020616 WindowsCodecs.dll
-a----      13/8/2025  10:55 a. m.         276992 WindowsCodecsExt.dll
-a----      18/5/2025  10:57 a. m.         118784 WindowsDefaultHeatProcessor.dll
-a----      13/8/2025  10:55 a. m.         158080 windowsdefenderapplicationguardcsp.dll
-a----      18/5/2025  10:58 a. m.         227840 windowslivelogin.dll
-a----      18/5/2025  10:58 a. m.          64640 WindowsManagementServiceWinRt.ProxyStub.dll
-a----      18/5/2025  10:57 a. m.         982528 windowsperformancerecordercontrol.dll
-a----      13/8/2025  10:55 a. m.        5027840 windowsudk.shellcommon.dll
-a----      18/5/2025  10:57 a. m.          55296 WinFax.dll
-a----      13/8/2025  10:55 a. m.         895640 winhttp.dll
-a----       28/2/2025  8:24 a. m.          86016 winhttpcom.dll
-a----      13/8/2025  10:55 a. m.        2245320 wininet.dll
-a----       28/2/2025  8:24 a. m.          77072 wininetlui.dll
-a----       14/3/2025  7:58 p. m.          37832 wininitext.dll
-a----       28/2/2025  8:24 a. m.         382464 winipcfile.dll
-a----       28/2/2025  8:24 a. m.         822784 winipcsecproc.dll
-a----        1/4/2024  3:22 a. m.          70656 winipsec.dll
-a----        8/7/2025  4:26 p. m.         157184 Winlangdb.dll
-a----        1/4/2024  3:22 a. m.          35328 winml.dll
-a----      17/6/2025  10:26 a. m.         195864 winmm.dll
-a----      13/8/2025  10:55 a. m.         119384 winmmbase.dll
-a----      17/6/2025  10:26 a. m.        1743360 winmsipc.dll
-a----        1/4/2024  3:22 a. m.          74240 WinMsoIrmProtector.dll
-a----        8/7/2025  4:26 p. m.          20992 winnlsres.dll
-a----      13/8/2025  10:55 a. m.          35208 winnsi.dll
-a----        1/4/2024  3:22 a. m.          70144 WinOpcIrmProtector.dll
-a----        1/4/2024  3:22 a. m.             33 winrm.cmd
-a----        1/4/2024  3:22 a. m.         204072 winrm.vbs
-a----       28/2/2025  8:23 a. m.          46112 winrnr.dll
-a----        1/4/2024  3:22 a. m.          44544 winrs.exe
-a----        1/4/2024  3:22 a. m.         101888 winrscmd.dll
-a----        1/4/2024  3:22 a. m.          25088 winrshost.exe
-a----        1/4/2024  3:22 a. m.           2048 winrsmgr.dll
-a----        1/4/2024  3:22 a. m.           9728 winrssrv.dll
-a----        1/4/2024  3:22 a. m.          17408 WinRTNetMUAHostServer.exe
-a----        1/4/2024  3:22 a. m.         128512 WinRtTracing.dll
-a----      18/5/2025  10:58 a. m.         322560 WinSATAPI.dll
-a----       28/2/2025  8:24 a. m.         210432 WinSCard.dll
-a----        1/4/2024  3:22 a. m.          16384 winshfhc.dll
-a----      13/8/2025  10:55 a. m.         319488 winsku.dll
-a----      13/8/2025  10:55 a. m.         566784 winspool.drv
-a----      18/5/2025  10:58 a. m.         838912 winsqlite3.dll
-a----        1/4/2024  3:22 a. m.          18432 WINSRPC.DLL
-a----      13/8/2025  10:55 a. m.         322856 winsta.dll
-a----        1/4/2024  3:22 a. m.         697344 WinSync.dll
-a----        1/4/2024  3:22 a. m.         191488 WinSyncMetastore.dll
-a----        1/4/2024  3:22 a. m.         114176 WinSyncProviders.dll
-a----      13/8/2025  10:55 a. m.         424624 wintrust.dll
-a----      13/8/2025  10:55 a. m.        1055240 WinTypes.dll
-a----      17/6/2025  10:27 a. m.          87040 WinUICohabitation.dll
-a----        1/4/2024  3:22 a. m.          25600 winusb.dll
-a----        1/4/2024  3:22 a. m.          10240 winver.exe
-a----      13/8/2025  10:55 a. m.         232960 wisp.dll
-a----       28/2/2025  8:24 a. m.          69312 wkscli.dll
-a----        1/4/2024  3:22 a. m.         110080 wkspbrokerAx.dll
-a----        1/4/2024  3:22 a. m.          18432 wksprtPS.dll
-a----      13/8/2025  10:55 a. m.         454040 wlanapi.dll
-a----      13/8/2025  10:55 a. m.         338432 wlancfg.dll
-a----        1/4/2024  3:22 a. m.         191488 wlandlg.dll
-a----      17/6/2025  10:27 a. m.          99328 wlanext.exe
-a----      13/8/2025  10:55 a. m.         332288 wlangpui.dll
-a----       28/2/2025  8:24 a. m.          17920 wlanhlp.dll
-a----        1/4/2024  3:22 a. m.         726528 wlanpref.dll
-a----      17/6/2025  10:27 a. m.         370176 wlanui.dll
-a----        1/4/2024  3:22 a. m.           3072 wlanutil.dll
-a----      13/8/2025  10:55 a. m.         401920 Wldap32.dll
-a----      13/8/2025  10:55 a. m.         370848 wldp.dll
-a----      13/8/2025  10:55 a. m.         133120 wlgpclnt.dll
-a----      18/5/2025  10:58 a. m.         563712 wlidcli.dll
-a----      18/5/2025  10:58 a. m.         242688 wlidcredprov.dll
-a----        1/4/2024  3:22 a. m.         100864 wlidfdp.dll
-a----       28/2/2025  8:23 a. m.          73728 wlidnsp.dll
-a----      17/6/2025  10:27 a. m.         539136 wlidprov.dll
-a----        1/4/2024  3:22 a. m.          30208 wlidres.dll
-a----        8/7/2025  4:26 p. m.         668432 WMADMOD.DLL
-a----        8/7/2025  4:26 p. m.         706576 WMADMOE.DLL
-a----       1/4/2024  12:30 p. m.         263464 WMASF.DLL
-a----      18/5/2025  10:58 a. m.          12288 wmcodecdspps.dll
-a----       1/4/2024  12:30 p. m.          35328 wmdmlog.dll
-a----       1/4/2024  12:30 p. m.          39936 wmdmps.dll
-a----        1/4/2024  3:22 a. m.           5632 wmdrmsdk.dll
-a----      17/6/2025  10:26 a. m.           2560 wmerror.dll
-a----        1/4/2024  3:22 a. m.           5120 wmi.dll
-a----        1/4/2024  3:22 a. m.          41472 wmiclnt.dll
-a----        1/4/2024  3:22 a. m.         138240 wmidcom.dll
-a----      18/5/2025  10:58 a. m.         157696 wmidx.dll
-a----        1/4/2024  3:22 a. m.          24576 wmiprop.dll
-a----        1/4/2024  3:22 a. m.         160768 wmitomi.dll
-a----       28/2/2025  8:24 a. m.        1138688 WMNetMgr.dll
-a----      13/8/2025  10:55 a. m.        9494528 wmp.dll
-a----       28/2/2025  8:24 a. m.         181248 wmpdxm.dll
-a----       28/2/2025  8:24 a. m.         238168 wmpeffects.dll
-a----      17/6/2025  10:26 a. m.         371200 WMPhoto.dll
-a----       28/2/2025  8:24 a. m.           2560 wmploc.DLL
-a----      18/5/2025  10:58 a. m.         120928 wmpps.dll
-a----       31/3/2024  4:23 p. m.         109568 wmpshell.dll
-a----       28/2/2025  8:24 a. m.          16384 wmsgapi.dll
-a----      17/6/2025  10:27 a. m.         866816 WMSPDMOD.DLL
-a----        8/7/2025  4:26 p. m.        1114112 WMSPDMOE.DLL
-a----      17/6/2025  10:26 a. m.        1901816 WMVCORE.DLL
-a----      13/8/2025  10:55 a. m.        2307800 WMVDECOD.DLL
-a----       1/4/2024  12:30 p. m.         188416 wmvdspa.dll
-a----        8/7/2025  4:26 p. m.        2136272 WMVENCOD.DLL
-a----        8/7/2025  4:26 p. m.         291928 WMVSDECD.DLL
-a----        8/7/2025  4:26 p. m.         401920 WMVSENCD.DLL
-a----        8/7/2025  4:26 p. m.         705024 WMVXENCD.DLL
-a----        1/4/2024  3:22 a. m.          29696 WofUtil.dll
-a----        8/7/2025  4:26 p. m.          59904 WordBreakers.dll
-a----      17/6/2025  10:26 a. m.          61952 WorkFoldersRes.dll
-a----      17/6/2025  10:27 a. m.           6144 wow32.dll
-a----       28/2/2025  8:24 a. m.          18432 wowreg32.exe
-a----      13/8/2025  10:55 a. m.        1255936 Wpc.dll
-a----      18/5/2025  10:58 a. m.         653824 WpcWebFilter.dll
-a----      13/8/2025  10:55 a. m.         580608 wpdshext.dll
-a----       28/2/2025  8:24 a. m.          29696 WPDShextAutoplay.exe
-a----       28/2/2025  8:24 a. m.          58880 WPDShServiceObj.dll
-a----       28/2/2025  8:24 a. m.         339968 WPDSp.dll
-a----      13/8/2025  10:55 a. m.        1060864 wpnapps.dll
-a----      13/8/2025  10:55 a. m.         339456 wpnclient.dll
-a----        1/4/2024  3:22 a. m.          11776 WpPortingLibrary.dll
-a----        1/4/2024  3:22 a. m.           4096 ws2help.dll
-a----      13/8/2025  10:55 a. m.         392064 ws2_32.dll
-a----       28/2/2025  8:24 a. m.           8192 wscadminui.exe
-a----      18/5/2025  10:58 a. m.         227848 wscapi.dll
-a----       14/3/2025  7:58 p. m.         180736 wscinterop.dll
-a----       28/2/2025  8:24 a. m.          26112 wscisvif.dll
-a----        1/4/2024  3:22 a. m.          12288 WSClient.dll
-a----       28/2/2025  8:24 a. m.          11264 wscproxystub.dll
-a----      13/8/2025  10:55 a. m.         185344 wscript.exe
-a----       28/2/2025  8:24 a. m.          70656 wscui.cpl
-a----      13/8/2025  10:55 a. m.         627712 WSDApi.dll
-a----      13/8/2025  10:55 a. m.          79360 wsdchngr.dll
-a----        1/4/2024  3:22 a. m.          21504 WsdProviderUtil.dll
-a----      13/8/2025  10:55 a. m.         581120 wsecedit.dll
-a----      18/5/2025  10:57 a. m.          81920 wshbth.dll
-a----       28/2/2025  8:24 a. m.          22016 wshcon.dll
-a----        8/7/2025  4:26 p. m.          16896 wshelper.dll
-a----      13/8/2025  10:55 a. m.          67584 wshext.dll
-a----        1/4/2024  3:22 a. m.          18040 wshhyperv.dll
-a----        1/4/2024  3:22 a. m.          11264 wship6.dll
-a----      13/8/2025  10:55 a. m.         110592 wshom.ocx
-a----        1/4/2024  3:22 a. m.          16384 wshqos.dll
-a----       28/2/2025  8:24 a. m.          15360 wshrm.dll
-a----        1/4/2024  3:22 a. m.          10752 WSHTCPIP.DLL
-a----        1/4/2024  3:22 a. m.          19712 wshunix.dll
-a----      17/6/2025  10:27 a. m.          27136 WsmAgent.dll
-a----        1/4/2024  3:22 a. m.           4675 wsmanconfig_schema.xml
-a----      17/6/2025  10:27 a. m.          37376 WSManHTTPConfig.exe
-a----      17/6/2025  10:27 a. m.          70656 WSManMigrationPlugin.dll
-a----       28/2/2025  8:24 a. m.         147968 WsmAuto.dll
-a----      17/6/2025  10:27 a. m.          10240 wsmplpxy.dll
-a----       28/2/2025  8:24 a. m.          38912 wsmprovhost.exe
-a----        1/4/2024  3:22 a. m.           1559 WsmPty.xsl
-a----      17/6/2025  10:27 a. m.          61952 WsmRes.dll
-a----      17/6/2025  10:27 a. m.        2342400 WsmSvc.dll
-a----        1/4/2024  3:22 a. m.           2426 WsmTxt.xsl
-a----       28/2/2025  8:24 a. m.         242176 WsmWmiPl.dll
-a----        1/4/2024  3:22 a. m.          53760 wsnmp32.dll
-a----        1/4/2024  3:22 a. m.          16384 wsock32.dll
-a----      13/8/2025  10:55 a. m.        1484672 wsp_fs.dll
-a----      13/8/2025  10:55 a. m.        1278848 wsp_health.dll
-a----       28/2/2025  8:24 a. m.         724424 wsp_sr.dll
-a----        1/4/2024  3:22 a. m.          83872 WSTPager.ax
-a----        8/7/2025  4:26 p. m.          51104 wtdccm.dll
-a----        1/4/2024  3:22 a. m.          26544 wtdsensor.dll
-a----      13/8/2025  10:55 a. m.          57912 wtsapi32.dll
-a----      13/8/2025  10:55 a. m.         205200 wuapi.dll
-a----        8/7/2025  4:26 p. m.         275968 wuceffects.dll
-a----        1/4/2024  3:22 a. m.          59904 wudriver.dll
-a----      18/5/2025  10:58 a. m.         119712 wups.dll
-a----      13/8/2025  10:55 a. m.         223744 wusa.exe
-a----      13/8/2025  10:55 a. m.         263592 wusys.dll
-a----       28/2/2025  8:24 a. m.         471552 wvc.dll
-a----      13/8/2025  10:55 a. m.         423936 WwaApi.dll
-a----        1/4/2024  3:22 a. m.          35328 WwaExt.dll
-a----      18/5/2025  10:58 a. m.         910768 WWAHost.exe
-a----       28/2/2025  8:24 a. m.         417368 WWanAPI.dll
-a----      13/8/2025  10:55 a. m.         169984 wwancfg.dll
-a----        1/4/2024  3:22 a. m.           3865 WwanFeatureTests.xml
-a----        1/4/2024  3:22 a. m.          62976 WwanPrfl.dll
-a----        1/4/2024  3:22 a. m.         163688 wwapi.dll
-a----        3/2/2006  8:41 a. m.          14032 x3daudio1_0.dll
-a----       5/3/2007  12:42 p. m.          15128 x3daudio1_1.dll
-a----      22/10/2007  3:37 a. m.          17928 X3DAudio1_2.dll
-a----        5/3/2008  4:00 p. m.          25608 X3DAudio1_3.dll
-a----       30/5/2008  2:17 p. m.          25608 X3DAudio1_4.dll
-a----     27/10/2008  10:04 a. m.          23376 X3DAudio1_5.dll
-a----       16/3/2009  2:18 p. m.          22360 X3DAudio1_6.dll
-a----       4/2/2010  10:01 a. m.          22360 X3DAudio1_7.dll
-a----        3/2/2006  8:42 a. m.         230096 xactengine2_0.dll
-a----      31/3/2006  12:39 p. m.         229584 xactengine2_1.dll
-a----      22/10/2007  3:39 a. m.         267272 xactengine2_10.dll
-a----       31/5/2006  7:24 a. m.         230168 xactengine2_2.dll
-a----       28/7/2006  9:30 a. m.         236824 xactengine2_3.dll
-a----       28/9/2006  4:05 p. m.         237848 xactengine2_4.dll
-a----      8/12/2006  12:02 p. m.         251672 xactengine2_5.dll
-a----       24/1/2007  3:27 p. m.         255848 xactengine2_6.dll
-a----        4/4/2007  6:55 p. m.         261480 xactengine2_7.dll
-a----       20/6/2007  8:46 p. m.         266088 xactengine2_8.dll
-a----      20/7/2007  12:57 a. m.         267112 xactengine2_9.dll
-a----        5/3/2008  4:03 p. m.         238088 xactengine3_0.dll
-a----       30/5/2008  2:18 p. m.         238088 xactengine3_1.dll
-a----      31/7/2008  10:41 a. m.         238088 xactengine3_2.dll
-a----     27/10/2008  10:04 a. m.         235856 xactengine3_3.dll
-a----       16/3/2009  2:18 p. m.         235352 xactengine3_4.dll
-a----        4/9/2009  5:44 p. m.         238936 xactengine3_5.dll
-a----       4/2/2010  10:01 a. m.         238936 xactengine3_6.dll
-a----        2/6/2010  4:55 a. m.         239960 xactengine3_7.dll
-a----       30/5/2008  2:17 p. m.          65032 XAPOFX1_0.dll
-a----      31/7/2008  10:41 a. m.          68616 XAPOFX1_1.dll
-a----     27/10/2008  10:04 a. m.          70992 XAPOFX1_2.dll
-a----        4/9/2009  5:44 p. m.          69464 XAPOFX1_3.dll
-a----       4/2/2010  10:01 a. m.          74072 XAPOFX1_4.dll
-a----        2/6/2010  4:55 a. m.          74072 XAPOFX1_5.dll
-a----        5/3/2008  4:03 p. m.         479752 XAudio2_0.dll
-a----       30/5/2008  2:19 p. m.         507400 XAudio2_1.dll
-a----      31/7/2008  10:40 a. m.         509448 XAudio2_2.dll
-a----     27/10/2008  10:04 a. m.         514384 XAudio2_3.dll
-a----       16/3/2009  2:18 p. m.         517448 XAudio2_4.dll
-a----        4/9/2009  5:44 p. m.         515416 XAudio2_5.dll
-a----       4/2/2010  10:01 a. m.         528216 XAudio2_6.dll
-a----        2/6/2010  4:55 a. m.         527192 XAudio2_7.dll
-a----        1/4/2024  3:22 a. m.           3584 XAudio2_8.dll
-a----        8/7/2025  4:26 p. m.         634880 XAudio2_9.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthManagerProxy.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthTokenBrokerExt.dll
-a----      17/6/2025  10:27 a. m.          23552 XblGameSaveProxy.dll
-a----        1/4/2024  3:22 a. m.          73216 xboxgipsynthetic.dll
-a----        1/4/2024  3:22 a. m.          44544 xcopy.exe
-a----      31/3/2006  12:39 p. m.          62672 xinput1_1.dll
-a----       28/7/2006  9:30 a. m.          62744 xinput1_2.dll
-a----        4/4/2007  6:53 p. m.          81768 xinput1_3.dll
-a----        1/4/2024  3:22 a. m.          37888 XInput1_4.dll
-a----        1/4/2024  3:22 a. m.           9216 XInput9_1_0.dll
-a----      13/8/2025  10:55 a. m.          84992 XInputUap.dll
-a----      13/8/2025  10:55 a. m.         106400 xmlfilter.dll
-a----      13/8/2025  10:55 a. m.         231416 xmllite.dll
-a----        1/4/2024  3:22 a. m.          26112 xmlprovi.dll
-a----      13/8/2025  10:55 a. m.         122880 xolehlp.dll
-a----      18/5/2025  10:58 a. m.         295424 XpsDocumentTargetPrint.dll
-a----       14/3/2025  7:57 p. m.         347648 XpsGdiConverter.dll
-a----      13/8/2025  10:55 a. m.        1031680 XpsPrint.dll
-a----       28/2/2025  8:24 a. m.         257536 xpspushlayer.dll
-a----        1/4/2024  3:22 a. m.        1115648 XpsRasterService.dll
-a----      13/8/2025  10:55 a. m.        1928704 xpsservices.dll
-a----      17/6/2025  10:26 a. m.         165888 XpsToPclmConverter.dll
-a----      17/6/2025  10:26 a. m.          76800 XpsToPwgrConverter.dll
-a----      17/6/2025  10:26 a. m.          66048 XpsToTiffConverter.dll
-a----        1/4/2024  3:22 a. m.           4014 xwizard.dtd
-a----       28/2/2025  8:24 a. m.          64512 xwizard.exe
-a----       28/2/2025  8:24 a. m.         384512 xwizards.dll
-a----       28/2/2025  8:24 a. m.         109056 xwreg.dll
-a----       28/2/2025  8:24 a. m.         214016 xwtpdui.dll
-a----       28/2/2025  8:24 a. m.         126464 xwtpw32.dll
-a----       28/2/2025  8:24 a. m.          84480 zipcontainer.dll
-a----      13/8/2025  10:55 a. m.         484864 zipfldr.dll
-a----       28/2/2025  8:24 a. m.          26624 ztrace_maps.dll


PS C:\WINDOWS\system32> cd ruta/de/tu/carpeta
cd : No se encuentra la ruta de acceso 'C:\WINDOWS\system32\ruta\de\tu\carpeta' porque no existe.
En línea: 1 Carácter: 1
+ cd ruta/de/tu/carpeta
+ ~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (C:\WINDOWS\system32\ruta\de\tu\carpeta:String) [Set-Location], ItemNotF
   oundException
    + FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.SetLocationCommand

PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32> uhhhjoje8yqid
uhhhjoje8yqid : El término 'uhhhjoje8yqid' no se reconoce como nombre de un cmdlet, función, archivo de script o
programa ejecutable. Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que
dicha ruta es correcta e inténtelo de nuevo.
En línea: 1 Carácter: 1
+ uhhhjoje8yqid
+ ~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (uhhhjoje8yqid:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32> dir


    Directorio: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       1/4/2024  12:27 p. m.                0409
d-----       16/8/2025  8:30 p. m.                1033
d-----       15/3/2025  5:13 p. m.                AdvancedInstallers
d-----       28/2/2025  8:26 a. m.                af-ZA
d-----       28/2/2025  8:26 a. m.                am-ET
d-----        1/4/2024  3:26 a. m.                AppLocker
d-----       28/2/2025  8:26 a. m.                ar-SA
d-----       28/2/2025  8:26 a. m.                as-IN
d-----       28/2/2025  8:26 a. m.                az-Latn-AZ
d-----       28/2/2025  8:26 a. m.                be-BY
d-----       28/2/2025  8:26 a. m.                bg-BG
d-----       28/2/2025  8:26 a. m.                bn-IN
d-----       28/2/2025  8:26 a. m.                bs-Latn-BA
d-----        1/4/2024  3:26 a. m.                Bthprops
d-----       28/2/2025  8:26 a. m.                ca-ES
d-----       28/2/2025  8:26 a. m.                ca-ES-valencia
d-----        1/4/2024  3:34 a. m.                catroot
d-----       28/2/2025  8:26 a. m.                chr-CHER-US
d-----       18/6/2025  6:31 p. m.                Com
d-----        1/4/2024  3:34 a. m.                config
d---s-        1/4/2024  3:34 a. m.                Configuration
d-----       28/2/2025  8:26 a. m.                cs-CZ
d-----       28/2/2025  8:26 a. m.                cy-GB
d-----       28/2/2025  8:26 a. m.                da-DK
d-----        1/4/2024  3:26 a. m.                DDFs
d-----       28/2/2025  8:26 a. m.                de-DE
d---s-       28/2/2025  8:29 a. m.                DiagSvcs
d-----        9/3/2025  6:55 p. m.                directx
d-----      30/8/2025  10:59 a. m.                Dism
d-----        1/4/2024  3:26 a. m.                downlevel
d-----      30/8/2025  10:59 a. m.                Drivers
d-----       1/4/2024  12:27 p. m.                DriverStore
d-----       28/2/2025  8:26 a. m.                el-GR
d-----       28/2/2025  8:19 a. m.                en
d-----       28/2/2025  8:26 a. m.                en-GB
d-----      30/8/2025  10:59 a. m.                en-US
d-----       1/4/2024  12:27 p. m.                es
d-----      30/8/2025  10:59 a. m.                es-ES
d-----      30/8/2025  10:59 a. m.                es-MX
d-----       28/2/2025  8:26 a. m.                et-EE
d-----       28/2/2025  8:26 a. m.                eu-ES
d---s-      30/8/2025  10:59 a. m.                F12
d-----       28/2/2025  8:26 a. m.                fa-IR
d-----       28/2/2025  8:26 a. m.                fi-FI
d-----       28/2/2025  8:26 a. m.                fil-PH
d-----       28/2/2025  8:26 a. m.                fr-CA
d-----       28/2/2025  8:26 a. m.                fr-FR
d-----       28/2/2025  8:19 a. m.                FxsTmp
d-----       28/2/2025  8:26 a. m.                ga-IE
d-----       28/2/2025  8:26 a. m.                gd-GB
d-----       28/2/2025  8:26 a. m.                gl-ES
d-----        1/4/2024  3:26 a. m.                GroupPolicy
d-----        1/4/2024  3:26 a. m.                GroupPolicyUsers
d-----       28/2/2025  8:26 a. m.                gu-IN
d-----       28/2/2025  8:26 a. m.                he-IL
d-----       28/2/2025  8:26 a. m.                hi-IN
d-----       28/2/2025  8:26 a. m.                hr-HR
d-----       28/2/2025  8:26 a. m.                hu-HU
d-----       28/2/2025  8:26 a. m.                hy-AM
d-----        1/4/2024  3:26 a. m.                icsxml
d-----       28/2/2025  8:26 a. m.                id-ID
d-----        1/4/2024  3:26 a. m.                IME
d-----        1/4/2024  3:26 a. m.                inetsrv
d-----        1/4/2024  3:26 a. m.                InputMethod
d-----       11/7/2025  3:31 p. m.                InstallShield
d-----        1/4/2024  3:26 a. m.                Ipmi
d-----       28/2/2025  8:26 a. m.                is-IS
d-----       28/2/2025  8:26 a. m.                it-IT
d-----       28/2/2025  8:26 a. m.                ja-JP
d-----       28/2/2025  8:26 a. m.                ka-GE
d-----        1/4/2024  3:26 a. m.                Keywords
d-----       28/2/2025  8:26 a. m.                kk-KZ
d-----       28/2/2025  8:26 a. m.                km-KH
d-----       28/2/2025  8:26 a. m.                kn-IN
d-----       28/2/2025  8:26 a. m.                ko-KR
d-----       28/2/2025  8:26 a. m.                kok-IN
d-----       28/2/2025  8:26 a. m.                lb-LU
d-----        1/4/2024  3:26 a. m.                Licenses
d-----       28/2/2025  8:26 a. m.                lo-LA
d-----       1/4/2024  12:30 p. m.                LogFiles
d-----       28/2/2025  8:26 a. m.                lt-LT
d-----       28/2/2025  8:26 a. m.                lv-LV
d---s-        1/4/2024  3:26 a. m.                lxss
d-----       1/4/2024  12:29 p. m.                MailContactsCalendarSync
d-----       28/2/2025  8:26 a. m.                mi-NZ
d-----      30/8/2025  10:59 a. m.                migration
d-----       18/6/2025  6:31 p. m.                migwiz
d-----       28/2/2025  8:26 a. m.                mk-MK
d-----       28/2/2025  8:26 a. m.                ml-IN
d-----       28/2/2025  8:26 a. m.                mr-IN
d-----       28/2/2025  8:26 a. m.                ms-MY
d-----        1/4/2024  3:26 a. m.                MSDRM
d-----        1/4/2024  3:26 a. m.                Msdtc
d-----       28/2/2025  8:26 a. m.                mt-MT
d-----       1/4/2024  12:27 p. m.                MUI
d-----       28/2/2025  8:26 a. m.                nb-NO
d-----        1/4/2024  3:26 a. m.                NDF
d-----       28/2/2025  8:26 a. m.                ne-NP
d-----        1/4/2024  3:26 a. m.                NetworkList
d-----       28/2/2025  8:26 a. m.                nl-NL
d-----       28/2/2025  8:26 a. m.                nn-NO
d---s-        1/4/2024  3:26 a. m.                Nui
d-----      30/8/2025  10:59 a. m.                oobe
d-----       28/2/2025  8:26 a. m.                or-IN
d-----       28/2/2025  8:26 a. m.                pa-IN
d-----       28/2/2025  8:26 a. m.                PerceptionSimulation
d-----       28/2/2025  8:26 a. m.                pl-PL
d-----       28/2/2025  8:19 a. m.                Printing_Admin_Scripts
d-----       28/2/2025  8:26 a. m.                pt-BR
d-----       28/2/2025  8:26 a. m.                pt-PT
d-----       28/2/2025  8:26 a. m.                qps-ploc
d-----       28/2/2025  8:26 a. m.                qps-plocm
d-----       28/2/2025  8:26 a. m.                quz-PE
d-----        1/4/2024  3:26 a. m.                ras
d-----        1/4/2024  3:26 a. m.                RasToast
d-----        1/4/2024  3:26 a. m.                Recovery
d-----        1/4/2024  3:26 a. m.                restore
d-----       28/2/2025  8:26 a. m.                ro-RO
d-----       28/2/2025  8:26 a. m.                ru-RU
d-----       11/7/2025  3:31 p. m.                setup
d-----        1/4/2024  3:26 a. m.                ShellExperiences
d-----       28/2/2025  8:26 a. m.                sk-SK
d-----       28/2/2025  8:26 a. m.                sl-SI
d-----       28/2/2025  8:19 a. m.                slmgr
d-----        1/4/2024  3:34 a. m.                SMI
d-----        1/4/2024  3:26 a. m.                Speech
d-----        1/4/2024  3:34 a. m.                Speech_OneCore
d-----        1/4/2024  3:26 a. m.                spp
d-----        1/4/2024  3:26 a. m.                sppui
d-----       28/2/2025  8:26 a. m.                sq-AL
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-BA
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-RS
d-----       28/2/2025  8:26 a. m.                sr-Latn-RS
d-----        1/4/2024  3:26 a. m.                sru
d-----       28/2/2025  8:26 a. m.                sv-SE
d-----       1/4/2024  12:27 p. m.                sysprep
d-----       28/2/2025  8:26 a. m.                ta-IN
d-----        1/4/2024  3:34 a. m.                Tasks
d-----       28/2/2025  8:26 a. m.                te-IN
d-----       28/2/2025  8:26 a. m.                th-TH
d-----       28/2/2025  8:26 a. m.                tr-TR
d-----       28/2/2025  8:26 a. m.                tt-RU
d-----       28/2/2025  8:26 a. m.                ug-CN
d-----       28/2/2025  8:26 a. m.                uk-UA
d-----       28/2/2025  8:26 a. m.                ur-PK
d-----       28/2/2025  8:26 a. m.                uz-Latn-UZ
d-----       28/2/2025  8:26 a. m.                vi-VN
d-----      30/8/2025  10:59 a. m.                wbem
d-----       28/2/2025  8:19 a. m.                WCN
d-----        1/4/2024  3:26 a. m.                WindowsPowerShell
d-----      30/8/2025  10:59 a. m.                WinMetadata
d-----       28/2/2025  8:19 a. m.                winrm
d-----       28/2/2025  8:26 a. m.                zh-CN
d-----       28/2/2025  8:26 a. m.                zh-TW
-a----        1/4/2024  3:22 a. m.           2151 12520437.cpx
-a----        1/4/2024  3:22 a. m.           2233 12520850.cpx
-a----      13/8/2025  10:55 a. m.          13208 3bc29097-7317-41d3-93b9-38a48f99d48a_mssrch.dll
-a----        1/4/2024  3:22 a. m.            232 @AppHelpToast.png
-a----        1/4/2024  3:22 a. m.            308 @AudioToastIcon.png
-a----        1/4/2024  3:22 a. m.            330 @EnrollmentToastIcon.png
-a----        1/4/2024  3:22 a. m.           1070 @VpnToastIcon.png
-a----        1/4/2024  3:22 a. m.            691 @WirelessDisplayToast.png
-a----      18/5/2025  10:58 a. m.         363008 aadauthhelper.dll
-a----      13/8/2025  10:55 a. m.        1259520 aadtb.dll
-a----      18/5/2025  10:57 a. m.         186296 aadWamExtension.dll
-a----      18/5/2025  10:57 a. m.         457216 AarSvc.dll
-a----      18/5/2025  10:57 a. m.         327680 AboveLockAppHost.dll
-a----      18/5/2025  10:57 a. m.         244224 accessibilitycpl.dll
-a----      31/3/2024  12:46 p. m.         213504 accountaccessor.dll
-a----      31/3/2024  12:44 p. m.         310784 AccountsRt.dll
-a----      13/8/2025  10:55 a. m.        2530944 AcGenral.dll
-a----      13/8/2025  10:55 a. m.         462336 AcLayers.dll
-a----        1/4/2024  3:22 a. m.           9216 acledit.dll
-a----      18/5/2025  10:57 a. m.         432640 aclui.dll
-a----      13/8/2025  10:55 a. m.         109568 acppage.dll
-a----      13/8/2025  10:55 a. m.         482816 AcSpecfc.dll
-a----       28/2/2025  8:24 a. m.         278528 ActionCenter.dll
-a----       28/2/2025  8:24 a. m.         108544 ActionCenterCPL.dll
-a----       28/2/2025  8:24 a. m.         136192 ActivationClient.dll
-a----      13/8/2025  10:55 a. m.         750080 ActivationManager.dll
-a----        1/4/2024  3:22 a. m.         228864 activeds.dll
-a----        1/4/2024  3:22 a. m.         112128 activeds.tlb
-a----       28/2/2025  8:24 a. m.        1417216 ActiveSyncProvider.dll
-a----      17/6/2025  10:26 a. m.         187904 actxprxy.dll
-a----        1/4/2024  3:22 a. m.          73728 AcWinRT.dll
-a----      17/6/2025  10:27 a. m.          38912 acwow64.dll
-a----       28/2/2025  8:24 a. m.          90112 AcXtrnal.dll
-a----        1/4/2024  3:22 a. m.          45056 AdaptiveCards.dll
-a----       28/2/2025  8:24 a. m.          54272 AddressParser.dll
-a----       14/3/2025  7:58 p. m.         436736 AdmTmpl.dll
-a----      18/5/2025  10:57 a. m.          71680 adprovider.dll
-a----       14/3/2025  7:57 p. m.         104448 adrclient.dll
-a----        1/4/2024  3:22 a. m.         201728 adsldp.dll
-a----       28/2/2025  8:24 a. m.         211968 adsldpc.dll
-a----        1/4/2024  3:22 a. m.          87040 adsmsext.dll
-a----        1/4/2024  3:22 a. m.         292864 adsnt.dll
-a----        8/7/2025  4:26 p. m.         940544 adtschema.dll
-a----        8/7/2025  4:26 p. m.         513960 advapi32.dll
-a----      17/6/2025  10:27 a. m.           2560 advapi32res.dll
-a----        1/4/2024  3:22 a. m.         124416 advpack.dll
-a----        1/4/2024  3:22 a. m.          30720 aeevts.dll
-a----      13/8/2025  10:55 a. m.         538224 aepic.dll
-a----      18/5/2025  10:57 a. m.         793088 agentactivationruntime.dll
-a----       28/2/2025  8:24 a. m.          13824 agentactivationruntimestarter.exe
-a----      18/5/2025  10:57 a. m.         837120 agentactivationruntimewindows.dll
-a----       31/3/2024  3:24 p. m.          18944 amcompat.tlb
-a----        1/4/2024  3:22 a. m.          72192 amsi.dll
-a----        1/4/2024  3:22 a. m.          82944 amstream.dll
-a----        1/4/2024  3:22 a. m.         212992 apds.dll
-a----      31/3/2024  12:47 p. m.          51712 APHostClient.dll
-a----      13/8/2025  10:55 a. m.         138240 ApiSetHost.AppExecutionAlias.dll
-a----      13/8/2025  10:55 a. m.         765552 AppContracts.dll
-a----       28/2/2025  8:23 a. m.         186368 AppExtension.dll
-a----      13/8/2025  10:55 a. m.         705072 apphelp.dll
-a----      18/5/2025  10:57 a. m.          30208 Apphlpdm.dll
-a----       28/2/2025  8:24 a. m.          57448 appidapi.dll
-a----       1/4/2024  12:30 p. m.         323584 AppIdPolicyEngineApi.dll
-a----       28/2/2025  8:24 a. m.          22016 appidtel.exe
-a----        1/4/2024  3:22 a. m.          45056 AppInstallerPrompt.Desktop.dll
-a----      13/8/2025  10:55 a. m.         291840 AppLockerCSP.dll
-a----       1/4/2024  12:30 p. m.         141312 AppManagementConfiguration.dll
-a----       1/4/2024  12:30 p. m.         162816 appmgmts.dll
-a----       1/4/2024  12:30 p. m.         378880 appmgr.dll
-a----      18/5/2025  10:58 a. m.         117760 AppointmentActivation.dll
-a----       28/2/2025  8:24 a. m.         602112 AppointmentApis.dll
-a----        8/7/2025  4:26 p. m.          11264 apprepapi.dll
-a----      13/8/2025  10:55 a. m.         614184 AppResolver.dll
-a----       28/2/2025  8:24 a. m.          27056 AppVClientPS.dll
-a----       28/2/2025  8:24 a. m.         144816 AppVDllSurrogate.exe
-a----        8/7/2025  4:26 p. m.        1282472 AppVEntSubsystems32.dll
-a----       12/3/2025  3:19 a. m.         652647 appverif.chm
-a----       12/3/2025  3:19 a. m.         108632 appverif.exe
-a----       12/3/2025  3:19 a. m.         108608 appverifUI.dll
-a----       28/2/2025  8:24 a. m.          15280 AppVSentinel.dll
-a----       28/2/2025  8:24 a. m.          19776 AppVTerminator.dll
-a----      13/8/2025  10:55 a. m.         534016 appwiz.cpl
-a----      13/8/2025  10:55 a. m.         353152 AppxAllUserStore.dll
-a----      18/5/2025  10:57 a. m.         215496 AppxApplicabilityEngine.dll
-a----      13/8/2025  10:55 a. m.        1145112 AppXDeploymentClient.dll
-a----      13/8/2025  10:55 a. m.        2167680 AppxPackaging.dll
-a----        1/4/2024  3:22 a. m.           3497 AppxProvisioning.xml
-a----      13/8/2025  10:55 a. m.         345600 AppxSip.dll
-a----      13/8/2025  10:54 a. m.        1237504 archiveint.dll
-a----       28/2/2025  8:24 a. m.          23040 ARP.EXE
-a----        1/4/2024  3:22 a. m.           2560 asferror.dll
-a----        1/4/2024  3:22 a. m.          23968 aspnet_counters.dll
-a----        1/4/2024  3:22 a. m.          54272 AssignedAccessRuntime.dll
-a----        1/4/2024  3:22 a. m.          77312 asycfilt.dll
-a----        1/4/2024  3:22 a. m.          25600 at.exe
-a----      18/5/2025  10:57 a. m.         103424 AtBroker.exe
-a----      18/5/2025  10:57 a. m.          84480 atl.dll
-a----        1/4/2024  3:22 a. m.          41984 atlthunk.dll
-a----      13/8/2025  10:55 a. m.          45568 atmlib.dll
-a----        1/4/2024  3:22 a. m.          19968 attrib.exe
-a----       1/4/2024  12:30 p. m.         247808 audiodev.dll
-a----      13/8/2025  10:55 a. m.        1836752 AudioEng.dll
-a----      13/8/2025  10:55 a. m.         414888 AUDIOKSE.dll
-a----      13/8/2025  10:55 a. m.        1541880 AudioSes.dll
-a----      17/6/2025  10:26 a. m.         127488 AuditNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          34304 auditpol.exe
-a----       28/2/2025  8:24 a. m.          64512 auditpolcore.dll
-a----      17/6/2025  10:26 a. m.          61440 AuditPolicyGPInterop.dll
-a----      17/6/2025  10:26 a. m.          95744 auditpolmsg.dll
-a----       28/2/2025  8:23 a. m.         158720 AuthBroker.dll
-a----      18/5/2025  10:58 a. m.         109568 AuthBrokerUI.dll
-a----      18/5/2025  10:57 a. m.          59392 AuthExt.dll
-a----        8/7/2025  4:26 p. m.         341504 authfwcfg.dll
-a----        1/4/2024  3:22 a. m.          28160 AuthFWGP.dll
-a----      13/8/2025  10:55 a. m.        5446656 AuthFWSnapin.dll
-a----        1/4/2024  3:22 a. m.         113152 AuthFWWizFwk.dll
-a----      13/8/2025  10:55 a. m.         223744 authui.dll
-a----      17/6/2025  10:27 a. m.         191488 authz.dll
-a----        1/4/2024  3:22 a. m.         966144 autochk.exe
-a----      13/8/2025  10:55 a. m.          58880 autofstx.exe
-a----        8/7/2025  4:26 p. m.          53248 AutomaticAppSignInPolicy.dll
-a----      18/5/2025  10:58 a. m.         151552 autopilot.dll
-a----       28/2/2025  8:24 a. m.         157696 autoplay.dll
-a----        1/4/2024  3:22 a. m.          73216 avicap32.dll
-a----        1/4/2024  3:22 a. m.         100864 avifil32.dll
-a----      17/6/2025  10:26 a. m.          30048 avrt.dll
-a----        1/4/2024  3:22 a. m.          41587 azman.msc
-a----       28/2/2025  8:24 a. m.         510464 azroles.dll
-a----        1/4/2024  3:22 a. m.         330240 azroleui.dll
-a----        1/4/2024  3:22 a. m.          26112 AzSqlExt.dll
-a----        1/4/2024  3:22 a. m.          62464 BackgroundMediaPolicy.dll
-a----        1/4/2024  3:22 a. m.          20288 backgroundTaskHost.exe
-a----        1/4/2024  3:22 a. m.          35328 BackgroundTransferHost.exe
-a----       28/2/2025  8:23 a. m.          13312 BamSettingsClient.dll
-a----       28/2/2025  8:24 a. m.         203696 basecsp.dll
-a----      13/8/2025  10:55 a. m.          85504 batmeter.dll
-a----        1/4/2024  3:22 a. m.          82944 bcastdvr.proxy.dll
-a----        1/4/2024  3:22 a. m.          89088 BcastDVRBroker.dll
-a----       28/2/2025  8:24 a. m.         381952 BcastDVRClient.dll
-a----       28/2/2025  8:24 a. m.         201728 BcastDVRCommon.dll
-a----      17/6/2025  10:26 a. m.         115760 bcd.dll
-a----      18/5/2025  10:57 a. m.         304840 BCP47Langs.dll
-a----      18/5/2025  10:57 a. m.         162304 BCP47mrm.dll
-a----      13/8/2025  10:55 a. m.         102312 bcrypt.dll
-a----      13/8/2025  10:55 a. m.         427200 bcryptprimitives.dll
-a----       28/2/2025  8:24 a. m.          88888 bdaplgin.ax
-a----      13/8/2025  10:55 a. m.         108032 bidispl.dll
-a----      13/8/2025  10:55 a. m.        6989824 BingMaps.dll
-a----       28/2/2025  8:24 a. m.         600064 BingOnlineServices.dll
-a----      13/8/2025  10:55 a. m.         343552 BioCredProv.dll
-a----      13/8/2025  10:55 a. m.         280064 BitLockerCsp.dll
-a----        1/4/2024  3:22 a. m.         191488 bitsadmin.exe
-a----       28/2/2025  8:24 a. m.          27648 bitsperf.dll
-a----       28/2/2025  8:24 a. m.          51200 BitsProxy.dll
-a----      13/8/2025  10:55 a. m.         320256 biwinrt.dll
-a----      13/8/2025  10:54 a. m.         182272 BluetoothApis.dll
-a----      17/6/2025  10:26 a. m.          84480 BluetoothOppPushClient.dll
-a----        1/4/2024  3:22 a. m.        3170304 boot.sdi
-a----        1/4/2024  3:22 a. m.          22984 bopomofo.uce
-a----        1/4/2024  3:22 a. m.          16384 BrokerFileDialog.dat
-a----        1/4/2024  3:22 a. m.         102400 BrokerFileDialog.dll
-a----        1/4/2024  3:22 a. m.          45056 browcli.dll
-a----        1/4/2024  3:22 a. m.          12288 browseui.dll
-a----      13/8/2025  10:55 a. m.         909824 BTAGService.dll
-a----      18/5/2025  10:57 a. m.         213504 bthprops.cpl
-a----      18/5/2025  10:57 a. m.         114688 BthRadioMedia.dll
-a----      13/8/2025  10:55 a. m.         151040 BthTelemetry.dll
-a----      17/6/2025  10:26 a. m.          38400 bthudtask.exe
-a----       28/2/2025  8:24 a. m.         125440 btpanui.dll
-a----        1/4/2024  3:22 a. m.          57856 BWContextHandler.dll
-a----       28/2/2025  8:23 a. m.          71168 ByteCodeGenerator.exe
-a----        8/7/2025  4:26 p. m.          87040 cabapi.dll
-a----        1/4/2024  3:22 a. m.         123928 cabinet.dll
-a----      13/8/2025  10:55 a. m.         176128 cabview.dll
-a----        1/4/2024  3:22 a. m.          28160 cacls.exe
-a----       28/2/2025  8:24 a. m.          26624 calc.exe
-a----      13/8/2025  10:55 a. m.          77312 CallButtons.dll
-a----      17/6/2025  10:26 a. m.          15360 CallButtons.ProxyStub.dll
-a----        1/4/2024  3:22 a. m.         146944 CallHistoryClient.dll
-a----        1/4/2024  3:22 a. m.          97280 CameraCaptureUI.dll
-a----       1/4/2024  12:30 p. m.          34120 CameraSettingsUIHost.exe
-a----        1/4/2024  3:22 a. m.          23184 camext.dll
-a----      13/8/2025  10:55 a. m.         344064 CapabilityAccessManagerClient.dll
-a----      17/6/2025  10:26 a. m.         306368 capauthz.dll
-a----      18/5/2025  10:57 a. m.          75776 capiprovider.dll
-a----        1/4/2024  3:22 a. m.          20992 capisp.dll
-a----       1/4/2024  12:30 p. m.          91648 CastingShellExt.dll
-a----        1/4/2024  3:22 a. m.         395776 catsrv.dll
-a----        1/4/2024  3:22 a. m.          24064 catsrvps.dll
-a----        1/4/2024  3:22 a. m.         419328 catsrvut.dll
-a----       28/2/2025  8:24 a. m.          72192 cca.dll
-a----        1/4/2024  3:22 a. m.         857088 cdosys.dll
-a----      13/8/2025  10:55 a. m.        5165568 cdp.dll
-a----      13/8/2025  10:55 a. m.        2422784 cdprt.dll
-a----        1/4/2024  3:22 a. m.         212992 cemapi.dll
-a----        1/4/2024  3:22 a. m.          33280 cero.rs
-a----      13/8/2025  10:55 a. m.         714752 certca.dll
-a----      13/8/2025  10:55 a. m.         397312 certcli.dll
-a----        8/7/2025  4:26 p. m.          39424 certCredProvider.dll
-a----       28/2/2025  8:24 a. m.          56320 certenc.dll
-a----      13/8/2025  10:55 a. m.        2461696 CertEnroll.dll
-a----      13/8/2025  10:55 a. m.          84992 CertEnrollCtrl.exe
-a----      13/8/2025  10:55 a. m.         338944 CertEnrollUI.dll
-a----        1/4/2024  3:22 a. m.          63081 certlm.msc
-a----        1/4/2024  3:22 a. m.        2009600 certmgr.dll
-a----        1/4/2024  3:22 a. m.          63070 certmgr.msc
-a----        1/4/2024  3:22 a. m.          57344 CertPKICmdlet.dll
-a----      18/5/2025  10:58 a. m.         146432 CertPolEng.dll
-a----      13/8/2025  10:55 a. m.         406528 certreq.exe
-a----      13/8/2025  10:55 a. m.        1307136 certutil.exe
-a----       1/4/2024  12:30 p. m.         241664 cewmdm.dll
-a----       28/2/2025  8:24 a. m.          67072 cfgbkend.dll
-a----      17/6/2025  10:26 a. m.         268656 cfgmgr32.dll
-a----        1/4/2024  3:22 a. m.          36272 cfmifs.dll
-a----        8/7/2025  4:26 p. m.          10240 cfmifsproxy.dll
-a----      13/8/2025  10:55 a. m.        5850112 Chakra.dll
-a----      18/5/2025  10:58 a. m.         131072 Chakradiag.dll
-a----       14/3/2025  7:58 p. m.         123392 Chakrathunk.dll
-a----      13/8/2025  10:55 a. m.         257536 charmap.exe
-a----        1/4/2024  3:22 a. m.         110592 chartv.dll
-a----       28/2/2025  8:24 a. m.         531968 ChatApis.dll
-a----        1/4/2024  3:22 a. m.          12800 chcp.com
-a----       28/2/2025  8:24 a. m.          36352 CheckNetIsolation.exe
-a----        1/4/2024  3:22 a. m.          23552 chkdsk.exe
-a----        1/4/2024  3:22 a. m.          19968 chkntfs.exe
-a----        1/4/2024  3:22 a. m.          28672 choice.exe
-a----        1/4/2024  3:22 a. m.         167640 chs_singlechar_pinyin.dat
-a----        1/4/2024  3:22 a. m.          11264 CHxReadingStringIME.dll
-a----        8/7/2025  4:26 p. m.         164352 cic.dll
-a----        1/4/2024  3:22 a. m.          42496 cipher.exe
-a----       1/4/2024  12:30 p. m.          33280 CIWmi.dll
-a----        1/4/2024  3:22 a. m.         519504 clbcatq.dll
-a----        8/7/2025  4:26 p. m.         145920 cldapi.dll
-a----        8/7/2025  4:26 p. m.         265728 cleanmgr.exe
-a----      13/8/2025  10:55 a. m.          72704 clfsw32.dll
-a----        1/4/2024  3:22 a. m.          80896 cliconfg.dll
-a----        1/4/2024  3:22 a. m.          29184 cliconfg.exe
-a----        1/4/2024  3:22 a. m.          37376 cliconfg.rll
-a----        1/4/2024  3:22 a. m.          25600 clip.exe
-a----      18/5/2025  10:58 a. m.         169984 ClipboardServer.dll
-a----       28/2/2025  8:24 a. m.         196912 Clipc.dll
-a----      13/8/2025  10:55 a. m.        1236896 CloudExperienceHostCommon.dll
-a----      18/5/2025  10:57 a. m.         212384 CloudExperienceHostUser.dll
-a----      18/5/2025  10:57 a. m.          72368 CloudNotifications.exe
-a----        1/4/2024  3:22 a. m.          14336 clrhost.dll
-a----      13/8/2025  10:55 a. m.        1034752 clusapi.dll
-a----        1/4/2024  3:22 a. m.          33792 cmcfg32.dll
-a----      13/8/2025  10:55 a. m.         286208 cmd.exe
-a----      18/5/2025  10:57 a. m.          34304 cmdext.dll
-a----        1/4/2024  3:22 a. m.         495616 cmdial32.dll
-a----        1/4/2024  3:22 a. m.          17920 cmdkey.exe
-a----        1/4/2024  3:22 a. m.          47616 cmdl32.exe
-a----      17/6/2025  10:26 a. m.          24576 cmgrcspps.dll
-a----        8/7/2025  4:26 p. m.         193936 cmifw.dll
-a----       28/2/2025  8:24 a. m.          31232 cmintegrator.dll
-a----        1/4/2024  3:22 a. m.          33792 cmlua.dll
-a----      13/8/2025  10:55 a. m.          90624 cmmon32.exe
-a----        1/4/2024  3:22 a. m.          24576 cmpbk32.dll
-a----        1/4/2024  3:22 a. m.          89600 cmstp.exe
-a----        1/4/2024  3:22 a. m.          16384 cmstplua.dll
-a----        1/4/2024  3:22 a. m.          46592 cmutil.dll
-a----        1/4/2024  3:22 a. m.         105472 cngcredui.dll
-a----      18/5/2025  10:57 a. m.          78848 cngprovider.dll
-a----        1/4/2024  3:22 a. m.          35840 cnvfat.dll
-a----        1/4/2024  3:22 a. m.          27648 cob-au.rs
-a----        1/4/2024  3:22 a. m.          70144 colbact.dll
-a----        8/7/2025  4:26 p. m.         206144 COLORCNV.DLL
-a----       28/2/2025  8:24 a. m.          86528 colorcpl.exe
-a----      13/8/2025  10:55 a. m.         136192 colorui.dll
-a----      13/8/2025  10:55 a. m.        2675976 combase.dll
-a----        1/4/2024  3:22 a. m.           8704 comcat.dll
-a----        8/7/2025  4:26 p. m.         584576 comctl32.dll
-a----      13/8/2025  10:55 a. m.         738304 comdlg32.dll
-a----        1/4/2024  3:22 a. m.         124118 comexp.msc
-a----      18/5/2025  10:57 a. m.         388040 coml2.dll
-a----        1/4/2024  3:22 a. m.          24064 comp.exe
-a----        1/4/2024  3:22 a. m.          43008 compact.exe
-a----        1/4/2024  3:22 a. m.         113256 compmgmt.msc
-a----        1/4/2024  3:22 a. m.           8960 compobj.dll
-a----      18/5/2025  10:57 a. m.         104960 ComposableShellProxyStub.dll
-a----      13/8/2025  10:55 a. m.         192184 CompPkgSup.dll
-a----       28/2/2025  8:24 a. m.         101376 compstui.dll
-a----        1/4/2024  3:22 a. m.          47616 ComputerDefaults.exe
-a----       28/2/2025  8:24 a. m.         117760 comrepl.dll
-a----      17/6/2025  10:26 a. m.           2560 comres.dll
-a----        1/4/2024  3:22 a. m.         233984 comsnap.dll
-a----       28/2/2025  8:24 a. m.        1364480 comsvcs.dll
-a----        1/4/2024  3:22 a. m.         631808 comuid.dll
-a----       11/6/2025  5:25 a. m.         259688 concrt140.dll
-a----      20/10/2024  3:58 p. m.         570936 concrt140d.dll
-a----      18/5/2025  10:57 a. m.          69632 ConfigureExpandedStorage.dll
-a----        1/4/2024  3:22 a. m.         256512 connect.dll
-a----        1/4/2024  3:22 a. m.          41984 ConnectedAccountState.dll
-a----       28/2/2025  8:24 a. m.         143872 console.dll
-a----      13/8/2025  10:55 a. m.         299520 ConsoleLogon.dll
-a----        8/7/2025  4:26 p. m.          81920 ContactActivation.dll
-a----       28/2/2025  8:24 a. m.         784896 ContactApis.dll
-a----      13/8/2025  10:55 a. m.         246272 container.dll
-a----      13/8/2025  10:55 a. m.        1397632 ContentDeliveryManager.Utilities.dll
-a----      17/6/2025  10:26 a. m.          99840 control.exe
-a----        1/4/2024  6:54 p. m.         275448 ControlLib32.dll
-a----        1/4/2024  3:22 a. m.          18944 convert.exe
-ar---      18/5/2025  10:58 a. m.         175168 coreglobconfig.dll
-a----      18/5/2025  10:57 a. m.         263680 CoreMas.dll
-a----      17/6/2025  10:26 a. m.         894120 CoreMessaging.dll
-a----       1/4/2024  12:30 p. m.          19968 CoreMmRes.dll
-a----       28/2/2025  8:24 a. m.         155064 CorePrivacySettingsStore.dll
-a----      17/6/2025  10:26 a. m.         466944 CoreShellAPI.dll
-a----      13/8/2025  10:55 a. m.        2708088 CoreUIComponents.dll
-a----        8/7/2025  4:26 p. m.          72704 correngine.dll
-a----      13/8/2025  10:55 a. m.         428544 CPFilters.dll
-a----        8/7/2025  4:26 p. m.         163240 CredentialUIBroker.exe
-a----        1/4/2024  3:22 a. m.          88576 CredProv2faHelper.dll
-a----      17/6/2025  10:26 a. m.          51712 CredProvCommonCore.dll
-a----        8/7/2025  4:26 p. m.         525824 CredProvDataModel.dll
-a----      13/8/2025  10:55 a. m.         105472 CredProvHelper.dll
-a----      13/8/2025  10:55 a. m.         349184 credprovhost.dll
-a----      13/8/2025  10:55 a. m.         327680 credprovs.dll
-a----      13/8/2025  10:55 a. m.         161792 credprovslegacy.dll
-a----        8/7/2025  4:26 p. m.          20480 credssp.dll
-a----      18/5/2025  10:57 a. m.          66560 credui.dll
-a----       14/3/2025  7:57 p. m.          31744 credwiz.exe
-a----        1/4/2024  3:22 a. m.         149019 crtdll.dll
-a----      13/8/2025  10:55 a. m.        1066600 crypt32.dll
-a----      13/8/2025  10:55 a. m.          33160 cryptbase.dll
-a----       28/2/2025  8:24 a. m.          26624 cryptdlg.dll
-a----        1/4/2024  3:22 a. m.          59904 cryptdll.dll
-a----        1/4/2024  3:22 a. m.          60416 cryptext.dll
-a----      18/5/2025  10:57 a. m.         170008 cryptnet.dll
-a----      13/8/2025  10:55 a. m.         389632 cryptngc.dll
-a----      18/5/2025  10:57 a. m.        1639400 cryptoss.dll
-a----        1/4/2024  3:22 a. m.         256512 CryptoWinRT.dll
-a----      13/8/2025  10:55 a. m.          77032 cryptsp.dll
-a----        1/4/2024  3:22 a. m.          53248 crypttpmeksvc.dll
-a----      18/5/2025  10:57 a. m.         296960 cryptui.dll
-a----        1/4/2024  3:22 a. m.         107008 cryptuiwizard.dll
-a----       28/2/2025  8:23 a. m.         101712 cryptxml.dll
-a----        1/4/2024  3:22 a. m.          41472 cscapi.dll
-a----        1/4/2024  3:22 a. m.          23040 cscdll.dll
-a----      18/5/2025  10:58 a. m.         197632 cscobj.dll
-a----      13/8/2025  10:55 a. m.         176640 cscript.exe
-a----        1/4/2024  3:22 a. m.          40448 csrr.rs
-a----        8/7/2025  4:26 p. m.          73956 ctac.json
-a----      18/5/2025  10:58 a. m.          38400 ctfmon.exe
-a----        1/4/2024  3:22 a. m.          27136 ctl3d32.dll
-a----        1/4/2024  3:22 a. m.          75264 cttune.exe
-a----        1/4/2024  3:22 a. m.          35840 cttunesvr.exe
-a----      13/8/2025  10:54 a. m.         633432 curl.exe
-a----       12/3/2025  3:19 a. m.          16264 cuzzapi.dll
-a----        1/4/2024  3:22 a. m.         225792 C_G18030.DLL
-a----        1/4/2024  3:22 a. m.          12800 c_GSM7.DLL
-a----        1/4/2024  3:22 a. m.          14848 C_IS2022.DLL
-a----        1/4/2024  3:22 a. m.          12800 C_ISCII.DLL
-a----      13/8/2025  10:55 a. m.        5387104 d2d1.dll
-a----       12/3/2025  3:26 a. m.         332800 D2D1Debug2.dll
-a----        1/4/2024  3:22 a. m.        1063424 d3d10.dll
-a----       28/2/2025  8:24 a. m.          34816 d3d10core.dll
-a----      18/5/2025  10:57 a. m.         339936 d3d10level9.dll
-a----       12/3/2025  3:26 a. m.          19024 d3d10ref.dll
-a----       12/3/2025  3:26 a. m.          18984 d3d10sdklayers.dll
-a----      13/8/2025  10:55 a. m.        7089592 d3d10warp.dll
-a----       28/2/2025  8:24 a. m.         156672 d3d10_1.dll
-a----       28/2/2025  8:24 a. m.          35840 d3d10_1core.dll
-a----      13/8/2025  10:55 a. m.        2058320 d3d11.dll
-a----        8/7/2025  4:26 p. m.         461312 d3d11on12.dll
-a----       12/3/2025  3:26 a. m.         645672 d3d11ref.dll
-a----       12/3/2025  3:26 a. m.         575488 d3d11sdklayers.dll
-a----       12/3/2025  3:26 a. m.         698368 d3d11_1sdklayers.dll
-a----       12/3/2025  3:26 a. m.         936960 d3d11_2sdklayers.dll
-a----      18/5/2025  10:57 a. m.         101288 D3D12.dll
-a----      13/8/2025  10:55 a. m.        2161120 D3D12Core.dll
-a----      13/8/2025  10:55 a. m.         740864 d3d8.dll
-a----        8/7/2025  4:26 p. m.          13312 d3d8thk.dll
-a----      13/8/2025  10:55 a. m.        1567112 d3d9.dll
-a----      13/8/2025  10:55 a. m.         611840 d3d9on12.dll
-a----       12/3/2007  4:42 p. m.        1123696 D3DCompiler_33.dll
-a----       16/5/2007  4:45 p. m.        1124720 D3DCompiler_34.dll
-a----       19/7/2007  6:14 p. m.        1358192 D3DCompiler_35.dll
-a----      12/10/2007  3:14 p. m.        1374232 D3DCompiler_36.dll
-a----        5/3/2008  3:56 p. m.        1420824 D3DCompiler_37.dll
-a----       30/5/2008  2:11 p. m.        1491992 D3DCompiler_38.dll
-a----      10/7/2008  11:00 a. m.        1493528 D3DCompiler_39.dll
-a----      15/10/2008  6:22 a. m.        2036576 D3DCompiler_40.dll
-a----        9/3/2009  3:27 p. m.        1846632 D3DCompiler_41.dll
-a----        4/9/2009  5:29 p. m.        1974616 D3DCompiler_42.dll
-a----      26/5/2010  11:41 a. m.        2106216 D3DCompiler_43.dll
-a----        8/7/2025  4:26 p. m.        4091904 D3DCompiler_47.dll
-a----        4/9/2009  5:29 p. m.        5501792 d3dcsx_42.dll
-a----      26/5/2010  11:41 a. m.        1868128 d3dcsx_43.dll
-a----      17/6/2025  10:26 a. m.         329728 d3dim.dll
-a----      17/6/2025  10:26 a. m.         404992 d3dim700.dll
-a----      17/6/2025  10:26 a. m.         596480 d3dramp.dll
-a----       12/3/2025  3:26 a. m.         376832 d3dref9.dll
-a----      18/5/2025  10:57 a. m.         128704 D3DSCache.dll
-a----      29/11/2006  1:06 p. m.         440080 d3dx10.dll
-a----       15/3/2007  4:57 p. m.         443752 d3dx10_33.dll
-a----       16/5/2007  4:45 p. m.         443752 d3dx10_34.dll
-a----       19/7/2007  6:14 p. m.         444776 d3dx10_35.dll
-a----       2/10/2007  9:56 a. m.         444776 d3dx10_36.dll
-a----       5/2/2008  11:07 p. m.         462864 d3dx10_37.dll
-a----       30/5/2008  2:11 p. m.         467984 d3dx10_38.dll
-a----      10/7/2008  11:01 a. m.         467984 d3dx10_39.dll
-a----      15/10/2008  6:22 a. m.         452440 d3dx10_40.dll
-a----        9/3/2009  3:27 p. m.         453456 d3dx10_41.dll
-a----        4/9/2009  5:29 p. m.         453456 d3dx10_42.dll
-a----      26/5/2010  11:41 a. m.         470880 d3dx10_43.dll
-a----        4/9/2009  5:29 p. m.         235344 d3dx11_42.dll
-a----      26/5/2010  11:41 a. m.         248672 d3dx11_43.dll
-a----        5/2/2005  7:45 p. m.        2222800 d3dx9_24.dll
-a----       18/3/2005  5:19 p. m.        2337488 d3dx9_25.dll
-a----       26/5/2005  3:34 p. m.        2297552 d3dx9_26.dll
-a----       22/7/2005  7:59 p. m.        2319568 d3dx9_27.dll
-a----       5/12/2005  6:09 p. m.        2323664 d3dx9_28.dll
-a----        3/2/2006  8:43 a. m.        2332368 d3dx9_29.dll
-a----      31/3/2006  12:40 p. m.        2388176 d3dx9_30.dll
-a----       28/9/2006  4:05 p. m.        2414360 d3dx9_31.dll
-a----      29/11/2006  1:06 p. m.        3426072 d3dx9_32.dll
-a----       12/3/2007  4:42 p. m.        3495784 d3dx9_33.dll
-a----       16/5/2007  4:45 p. m.        3497832 d3dx9_34.dll
-a----       19/7/2007  6:14 p. m.        3727720 d3dx9_35.dll
-a----      12/10/2007  3:14 p. m.        3734536 d3dx9_36.dll
-a----        5/3/2008  3:56 p. m.        3786760 D3DX9_37.dll
-a----       30/5/2008  2:11 p. m.        3850760 D3DX9_38.dll
-a----      10/7/2008  11:00 a. m.        3851784 D3DX9_39.dll
-a----      15/10/2008  6:22 a. m.        4379984 D3DX9_40.dll
-a----        9/3/2009  3:27 p. m.        4178264 D3DX9_41.dll
-a----        4/9/2009  5:29 p. m.        1892184 D3DX9_42.dll
-a----      26/5/2010  11:41 a. m.        1998168 D3DX9_43.dll
-a----        1/4/2024  3:22 a. m.          58880 d3dxof.dll
-a----        1/4/2024  3:22 a. m.           9216 dabapi.dll
-a----       14/3/2025  7:58 p. m.         273408 DaOtpCredentialProvider.dll
-a----        1/4/2024  3:22 a. m.          62464 dataclen.dll
-a----      17/6/2025  10:26 a. m.         293376 DataExchange.dll
-a----        1/4/2024  3:22 a. m.          81408 davclnt.dll
-a----        1/4/2024  3:22 a. m.          22528 davhlpr.dll
-a----       28/2/2025  8:24 a. m.         329728 DavSyncProvider.dll
-a----      13/8/2025  10:55 a. m.         876032 daxexec.dll
-a----      13/8/2025  10:55 a. m.         206336 dbgcore.dll
-a----        1/4/2024  3:22 a. m.        6097408 dbgeng.dll
-a----      17/6/2025  10:26 a. m.        1851808 dbghelp.dll
-a----        1/4/2024  3:22 a. m.         720896 DbgModel.dll
-a----        1/4/2024  3:22 a. m.         109568 dbnetlib.dll
-a----        1/4/2024  3:22 a. m.          19968 dbnmpntw.dll
-a----      18/5/2025  10:57 a. m.         105472 dccw.exe
-a----       28/2/2025  8:24 a. m.          12288 dciman32.dll
-a----        1/4/2024  3:22 a. m.          10752 dcomcnfg.exe
-a----      13/8/2025  10:55 a. m.        1671984 dcomp.dll
-a----        1/4/2024  3:22 a. m.          27056 DDACLSys.dll
-a----      13/8/2025  10:55 a. m.         321536 ddisplay.dll
-a----        1/4/2024  3:22 a. m.          41472 ddodiag.exe
-a----        1/4/2024  3:22 a. m.          11776 DDOIProxy.dll
-a----        1/4/2024  3:22 a. m.          42824 DDORes.dll
-a----      13/8/2025  10:55 a. m.         541696 ddraw.dll
-a----        8/7/2025  4:26 p. m.          43008 ddrawex.dll
-a----        1/4/2024  3:22 a. m.           4802 DefaultAccountTile.png
-a----        1/4/2024  3:22 a. m.          20240 DefaultDeviceManager.dll
-a----        1/4/2024  3:22 a. m.          22016 DefaultPrinterProvider.dll
-a----        1/4/2024  3:22 a. m.          25600 delegatorprovider.dll
-a----      18/5/2025  10:57 a. m.         202752 desk.cpl
-a----        1/4/2024  3:22 a. m.          41984 DesktopShellAppStateContract.dll
-a----        1/4/2024  3:22 a. m.         103392 DevDispItemProvider.dll
-a----       28/2/2025  8:24 a. m.         102416 devenum.dll
-a----      18/5/2025  10:57 a. m.         211832 deviceaccess.dll
-a----      18/5/2025  10:58 a. m.          79072 deviceassociation.dll
-a----      13/8/2025  10:55 a. m.         223232 DeviceCenter.dll
-a----      18/5/2025  10:58 a. m.          56320 DeviceCredential.dll
-a----        1/4/2024  3:22 a. m.          31232 DeviceDisplayStatusManager.dll
-a----      13/8/2025  10:55 a. m.        2534400 DeviceFlows.DataModel.dll
-a----      13/8/2025  10:55 a. m.         226304 devicengccredprov.dll
-a----       28/2/2025  8:24 a. m.         260096 DevicePairing.dll
-a----      17/6/2025  10:26 a. m.          93184 DevicePairingFolder.dll
-a----      18/5/2025  10:56 a. m.          21504 DevicePairingProxy.dll
-a----        1/4/2024  3:22 a. m.          90624 DevicePairingWizard.exe
-a----       28/2/2025  8:24 a. m.          76720 DeviceReactivation.dll
-a----      13/8/2025  10:55 a. m.          91136 DeviceSetupStatusProvider.dll
-a----        1/4/2024  3:22 a. m.          12800 DeviceUxRes.dll
-a----        1/4/2024  3:22 a. m.         145622 devmgmt.msc
-a----        8/7/2025  4:26 p. m.         863232 devmgr.dll
-a----        1/4/2024  3:22 a. m.         143032 devobj.dll
-a----       28/2/2025  8:24 a. m.          58368 devrtl.dll
-a----       14/3/2025  7:57 p. m.         102912 dfrgui.exe
-a----        1/4/2024  3:22 a. m.          45568 dfscli.dll
-a----       28/2/2025  8:24 a. m.        1205248 dfshim.dll
-a----        1/4/2024  3:22 a. m.          65536 DfsShlEx.dll
-a----      13/8/2025  10:55 a. m.          31632 dhcpcmonitor.dll
-a----      13/8/2025  10:55 a. m.         368016 dhcpcore.dll
-a----      13/8/2025  10:55 a. m.         257408 dhcpcore6.dll
-a----      13/8/2025  10:55 a. m.         103296 dhcpcsvc.dll
-a----      13/8/2025  10:55 a. m.          88448 dhcpcsvc6.dll
-a----        1/4/2024  3:22 a. m.         143360 dhcpsapi.dll
-a----       28/2/2025  8:24 a. m.          54272 diagnosticdataquery.dll
-a----      13/8/2025  10:55 a. m.          38824 DiagnosticDataSettings.dll
-a----        1/4/2024  3:22 a. m.          91648 DiagnosticInvoker.dll
-a----       28/2/2025  8:24 a. m.         169472 dialclient.dll
-a----      17/6/2025  10:27 a. m.          33280 dialer.exe
-a----       28/2/2025  8:24 a. m.          45056 DialogBlockerProc.dll
-a----      18/5/2025  10:57 a. m.         363520 DictationManager.dll
-a----      18/5/2025  10:57 a. m.         356864 difxapi.dll
-a----      13/8/2025  10:55 a. m.          90624 dimsjob.dll
-a----      18/5/2025  10:57 a. m.          62976 dimsroam.dll
-a----       28/2/2025  8:24 a. m.         141824 dinput.dll
-a----       28/2/2025  8:24 a. m.         176640 dinput8.dll
-a----        1/4/2024  3:22 a. m.          20992 Direct2DDesktop.dll
-a----      13/8/2025  10:55 a. m.         517096 directmanipulation.dll
-a----        1/4/2024  3:22 a. m.        5132720 directml.dll
-a----       14/3/2025  7:57 p. m.         107984 directsr.dll
-a----      13/8/2025  10:55 a. m.         344048 directxdatabasehelper.dll
-a----        1/4/2024  3:22 a. m.          47682 diskmgmt.msc
-a----        1/4/2024  3:22 a. m.         153600 diskpart.exe
-a----        1/4/2024  3:22 a. m.          22016 diskperf.exe
-a----        1/4/2024  3:22 a. m.          47616 diskusage.exe
-a----        1/4/2024  3:22 a. m.         237984 Dism.exe
-a----      13/8/2025  10:55 a. m.         934272 DismApi.dll
-a----      13/8/2025  10:55 a. m.         456192 DispBroker.dll
-a----       28/2/2025  8:24 a. m.          15360 dispex.dll
-a----        1/4/2024  3:22 a. m.         141312 Display.dll
-a----       14/3/2025  7:57 p. m.         112128 DisplayManager.dll
-a----        1/4/2024  3:22 a. m.          14336 djctq.rs
-a----        1/4/2024  3:22 a. m.          20800 dllhost.exe
-a----        1/4/2024  3:22 a. m.          11264 dllhst3g.exe
-a----        8/7/2025  4:26 p. m.         286720 dlnashext.dll
-a----       14/3/2025  7:57 p. m.           6656 DMAlertListener.ProxyStub.dll
-a----       14/3/2025  7:57 p. m.          55296 DmApiSetExtImplDesktop.dll
-a----      17/6/2025  10:26 a. m.           2560 DMAppsRes.dll
-a----      18/5/2025  10:57 a. m.          59392 dmband.dll
-a----       14/3/2025  7:57 p. m.         114688 dmcfgutils.dll
-a----      13/8/2025  10:55 a. m.         440112 dmcmnutils.dll
-a----        1/4/2024  3:22 a. m.          11776 dmcommandlineutils.dll
-a----       28/2/2025  8:24 a. m.          76800 dmcompos.dll
-a----      17/6/2025  10:26 a. m.         303616 dmdlgs.dll
-a----        1/4/2024  3:22 a. m.         216576 dmdskmgr.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres2.dll
-a----      13/8/2025  10:55 a. m.         894976 dmenrollengine.dll
-a----      18/5/2025  10:57 a. m.         233984 dmime.dll
-a----      17/6/2025  10:26 a. m.          22016 dmintf.dll
-a----        1/4/2024  3:22 a. m.          12288 dmiso8601utils.dll
-a----      17/6/2025  10:26 a. m.          66048 dmloader.dll
-a----       28/2/2025  8:24 a. m.          45568 dmocx.dll
-a----        1/4/2024  3:22 a. m.          24064 dmoleaututils.dll
-a----        1/4/2024  3:22 a. m.          34816 dmprocessxmlfiltered.dll
-a----       14/3/2025  7:57 p. m.          21504 dmpushproxy.dll
-a----       14/3/2025  7:57 p. m.        2986456 DMRCDecoder.dll
-a----      18/5/2025  10:57 a. m.         120832 dmscript.dll
-a----       28/2/2025  8:24 a. m.         123904 dmstyle.dll
-a----       28/2/2025  8:24 a. m.         117248 dmsynth.dll
-a----      17/6/2025  10:26 a. m.         148480 dmusic.dll
-a----      17/6/2025  10:26 a. m.          22016 dmutil.dll
-a----        1/4/2024  3:22 a. m.         159232 dmvdsitf.dll
-a----       28/2/2025  8:24 a. m.         115200 dmview.ocx
-a----      18/5/2025  10:57 a. m.         111104 dmxmlhelputils.dll
-a----      13/8/2025  10:55 a. m.         901832 dnsapi.dll
-a----      13/8/2025  10:55 a. m.         139672 dnscmmc.dll
-a----        1/4/2024  3:22 a. m.          36352 docprop.dll
-a----      13/8/2025  10:55 a. m.        1016024 DolbyDecMFT.dll
-a----      17/6/2025  10:26 a. m.          38264 DolbyDecMFT_redirect.dll
-a----        1/4/2024  3:22 a. m.          16896 doskey.exe
-a----      17/6/2025  10:26 a. m.         138240 dot3api.dll
-a----        1/4/2024  3:22 a. m.          56832 dot3cfg.dll
-a----      18/5/2025  10:57 a. m.          80896 dot3gpclnt.dll
-a----      13/8/2025  10:55 a. m.         300544 dot3gpui.dll
-a----       28/2/2025  8:24 a. m.          85504 dot3msm.dll
-a----        1/4/2024  3:22 a. m.         294912 dot3ui.dll
-a----        1/4/2024  3:22 a. m.          13824 dpapi.dll
-a----        1/4/2024  3:22 a. m.          73728 dpapimig.exe
-a----      18/5/2025  10:57 a. m.          70656 dpapiprovider.dll
-a----        1/4/2024  3:22 a. m.          77824 DpiScaling.exe
-a----       17/6/2025  3:46 p. m.          23040 dplaysvr.exe
-a----       17/6/2025  3:47 p. m.         226816 dplayx.dll
-a----       17/6/2025  3:47 p. m.          27136 dpmodemx.dll
-a----       17/6/2025  3:46 p. m.           5120 dpnaddr.dll
-a----       17/6/2025  3:47 p. m.          63488 dpnathlp.dll
-a----       17/6/2025  3:47 p. m.         401408 dpnet.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhpast.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhupnp.dll
-a----       17/6/2025  3:47 p. m.           5120 dpnlobby.dll
-a----       17/6/2025  3:47 p. m.          23040 dpnsvr.exe
-a----       17/6/2025  3:47 p. m.          48640 dpwsockx.dll
-a----        8/7/2025  4:26 p. m.         861072 dpx.dll
-a----        1/4/2024  3:22 a. m.          42496 DragDropExperienceDataExchangeDelegated.dll
-a----      17/6/2025  10:26 a. m.          68608 driverquery.exe
-a----        1/4/2024  3:22 a. m.          22016 drprov.dll
-a----      13/8/2025  10:55 a. m.         198656 drvsetup.dll
-a----      13/8/2025  10:55 a. m.        1215888 drvstore.dll
-a----       28/2/2025  8:24 a. m.          40448 dsauth.dll
-a----        1/4/2024  3:22 a. m.         144384 DscCoreConfProv.dll
-a----       28/2/2025  8:23 a. m.          42928 dsclient.dll
-a----      18/5/2025  10:57 a. m.         157184 dsdmo.dll
-a----        1/4/2024  3:22 a. m.         110080 dskquota.dll
-a----        1/4/2024  3:22 a. m.         199168 dskquoui.dll
-a----      17/6/2025  10:26 a. m.         458752 dsound.dll
-a----        1/4/2024  3:22 a. m.          23552 dsparse.dll
-a----        1/4/2024  3:22 a. m.         153088 dsprop.dll
-a----       28/2/2025  8:23 a. m.         154112 dsquery.dll
-a----      13/8/2025  10:55 a. m.        1270640 dsreg.dll
-a----        1/4/2024  3:22 a. m.          26328 dsrole.dll
-a----        1/4/2024  3:24 a. m.         215943 dssec.dat
-a----        1/4/2024  3:22 a. m.          49664 dssec.dll
-a----      17/6/2025  10:26 a. m.         138992 dssenh.dll
-a----        1/4/2024  3:22 a. m.         136192 Dsui.dll
-a----        1/4/2024  3:22 a. m.          73728 dsuiext.dll
-a----      17/6/2025  10:26 a. m.          48128 dswave.dll
-a----      18/5/2025  10:58 a. m.         105472 dtdump.exe
-a----      17/6/2025  10:26 a. m.          77312 dtsh.dll
-a----      17/6/2025  10:26 a. m.        1474560 dui70.dll
-a----      13/8/2025  10:55 a. m.         544768 duser.dll
-a----        1/4/2024  3:22 a. m.          42496 dusmapi.dll
-a----        1/4/2024  3:22 a. m.          12800 dvdplay.exe
-a----      13/8/2025  10:55 a. m.         152456 dwmapi.dll
-a----        8/7/2025  4:26 p. m.        2143744 DWrite.dll
-a----      18/5/2025  10:57 a. m.         206848 DWWIN.EXE
-a----      13/8/2025  10:55 a. m.         235648 DXCore.dll
-a----      13/8/2025  10:55 a. m.         307200 dxdiag.exe
-a----      13/8/2025  10:55 a. m.         432640 dxdiagn.dll
-a----      13/8/2025  10:55 a. m.        1061528 dxgi.dll
-a----       12/3/2025  3:26 a. m.          97280 DXGIDebug.dll
-a----        1/4/2024  3:22 a. m.        1155504 dxilconv.dll
-a----      17/6/2025  10:26 a. m.           5632 dxmasf.dll
-a----        1/4/2024  3:22 a. m.         256000 DxpTaskSync.dll
-a----        1/4/2024  3:22 a. m.         403968 dxtmsft.dll
-a----        1/4/2024  3:22 a. m.         268800 dxtrans.dll
-a----      17/6/2025  10:26 a. m.         134392 dxva2.dll
-a----        8/7/2025  4:26 p. m.         270336 eapp3hst.dll
-a----      18/5/2025  10:57 a. m.         217088 eappcfg.dll
-a----       28/2/2025  8:24 a. m.          87552 eappgnui.dll
-a----      13/8/2025  10:55 a. m.         307712 eapphost.dll
-a----       28/2/2025  8:24 a. m.          67584 eappprxy.dll
-a----        8/7/2025  4:26 p. m.          81920 eapprovp.dll
-a----      13/8/2025  10:55 a. m.         224768 eapputil.dll
-a----        8/7/2025  4:26 p. m.         132608 eapsimextdesktop.dll
-a----        8/7/2025  4:26 p. m.         127488 EapTeapConfig.dll
-a----        1/4/2024  3:22 a. m.          85504 EapTeapExt.dll
-a----      13/8/2025  10:55 a. m.         283136 EaseOfAccessDialog.exe
-a----      13/8/2025  10:55 a. m.         147456 easwrt.dll
-a----      13/8/2025  10:55 a. m.       20147712 edgehtml.dll
-a----      13/8/2025  10:55 a. m.         373248 edgeIso.dll
-a----       14/3/2025  7:58 p. m.         728576 EdgeManager.dll
-a----        8/7/2025  4:26 p. m.          92672 EditBufferTestHook.dll
-a----       28/2/2025  8:24 a. m.         219624 EditionUpgradeHelper.dll
-a----      18/5/2025  10:58 a. m.         254176 EditionUpgradeManagerObj.dll
-a----       28/2/2025  8:23 a. m.         117248 edpauditapi.dll
-a----       28/2/2025  8:23 a. m.          56320 edpnotify.exe
-a----       28/2/2025  8:23 a. m.         103424 edputil.dll
-a----       28/2/2025  8:23 a. m.         109056 efsadu.dll
-a----        8/7/2025  4:26 p. m.          74752 efsext.dll
-a----        1/4/2024  3:22 a. m.          12800 efsui.exe
-a----        1/4/2024  3:22 a. m.         107520 efsutil.dll
-a----        8/7/2025  4:26 p. m.         593920 efswrt.dll
-a----       28/2/2025  8:24 a. m.         119296 EhStorAPI.dll
-a----        1/4/2024  3:22 a. m.         121344 EhStorAuthn.exe
-a----        1/4/2024  3:22 a. m.         108032 EhStorPwdMgr.dll
-a----        1/4/2024  3:22 a. m.         185344 els.dll
-a----       28/2/2025  8:24 a. m.          62976 ELSCore.dll
-a----        1/4/2024  3:22 a. m.         122368 elshyph.dll
-a----       14/3/2025  7:58 p. m.         593920 elslad.dll
-a----       28/2/2025  8:24 a. m.          25088 elsTrans.dll
-a----       28/2/2025  8:24 a. m.         758272 EmailApis.dll
-a----        1/4/2024  3:22 a. m.          43520 embeddedmodesvcapi.dll
-a----        1/4/2024  3:22 a. m.          27136 encapi.dll
-a----      18/5/2025  10:57 a. m.          44544 enrollmentapi.dll
-a----        1/4/2024  3:22 a. m.          13312 EnterpriseAppMgmtClient.dll
-a----      18/5/2025  10:57 a. m.          90112 enterpriseresourcemanager.dll
-a----        1/4/2024  3:22 a. m.          72192 eqossnap.dll
-a----        1/4/2024  3:22 a. m.         148992 ErrorDetails.dll
-a----        1/4/2024  3:22 a. m.          41472 ErrorDetailsCore.dll
-a----      18/5/2025  10:57 a. m.         352256 es.dll
-a----      18/5/2025  10:57 a. m.          40448 EsdSip.dll
-a----      18/5/2025  10:57 a. m.        3607552 esent.dll
-a----        1/4/2024  3:22 a. m.          68096 esentprf.dll
-a----      18/5/2025  10:57 a. m.         762368 esentutl.exe
-a----      18/5/2025  10:57 a. m.         623616 esevss.dll
-a----        1/4/2024  3:22 a. m.          30208 esrb.rs
-a----        1/4/2024  3:22 a. m.           2560 ETWCoreUIComponentsResources.dll
-a----        1/4/2024  3:22 a. m.          94208 ETWESEProviderResources.dll
-a----        1/4/2024  3:22 a. m.          41984 EtwRundown.dll
-a----        1/4/2024  3:22 a. m.         314880 eudcedit.exe
-a----        1/4/2024  3:22 a. m.          23552 eventcls.dll
-a----      17/6/2025  10:26 a. m.          34816 eventcreate.exe
-a----        1/4/2024  3:22 a. m.          17363 EventViewer_EventDetails.xsl
-a----       28/2/2025  8:24 a. m.          81408 eventvwr.exe
-a----        1/4/2024  3:22 a. m.         145127 eventvwr.msc
-a----      17/6/2025  10:26 a. m.         577024 evr.dll
-a----      18/5/2025  10:57 a. m.         300680 ExecModelClient.dll
-a----        1/4/2024  3:22 a. m.          29184 execmodelproxy.dll
-a----        1/4/2024  3:22 a. m.          39936 expand.exe
-a----      13/8/2025  10:55 a. m.        2701312 explorer.exe
-a----      13/8/2025  10:55 a. m.        2141696 ExplorerFrame.dll
-a----        1/4/2024  3:22 a. m.         380957 expsrv.dll
-a----       28/2/2025  8:24 a. m.         221184 ExSMime.dll
-a----        1/4/2024  3:22 a. m.          32256 extrac32.exe
-a----       28/2/2025  8:24 a. m.          19456 ExtrasXmlParser.dll
-a----        1/4/2024  3:22 a. m.           8704 f3ahvoas.dll
-a----        1/4/2024  3:22 a. m.          12288 FamilySafetyExt.dll
-a----      13/8/2025  10:55 a. m.         446304 Faultrep.dll
-a----        1/4/2024  3:22 a. m.          23040 fc.exe
-a----      13/8/2025  10:55 a. m.         614400 fcon.dll
-a----      13/8/2025  10:55 a. m.         116224 fdBth.dll
-a----        1/4/2024  3:22 a. m.          10240 fdBthProxy.dll
-a----        1/4/2024  3:22 a. m.          28160 FdDevQuery.dll
-a----       28/2/2025  8:23 a. m.         137728 fde.dll
-a----        1/4/2024  3:22 a. m.         134656 fdeploy.dll
-a----        1/4/2024  3:22 a. m.          49664 fdPnp.dll
-a----       28/2/2025  8:24 a. m.         169472 fdprint.dll
-a----        1/4/2024  3:22 a. m.          23040 fdProxy.dll
-a----      13/8/2025  10:54 a. m.         136192 fdSSDP.dll
-a----        1/4/2024  3:22 a. m.          93184 fdWCN.dll
-a----        1/4/2024  3:22 a. m.          25600 fdWNet.dll
-a----      18/5/2025  10:56 a. m.         131584 fdWSD.dll
-a----        8/7/2025  4:26 p. m.         224256 feclient.dll
-a----       28/2/2025  8:23 a. m.          54784 ffbroker.dll
-a----      13/8/2025  10:55 a. m.         285184 fidocredprov.dll
-a----       28/2/2025  8:24 a. m.         297984 filemgmt.dll
-a----        1/4/2024  3:22 a. m.          15360 find.exe
-a----        1/4/2024  3:22 a. m.          55808 findnetprinters.dll
-a----        1/4/2024  3:22 a. m.          31232 findstr.exe
-a----       28/2/2025  8:24 a. m.          13824 finger.exe
-a----      18/5/2025  10:58 a. m.         112128 fingerprintcredential.dll
-a----      13/8/2025  10:55 a. m.         521728 FirewallAPI.dll
-a----      18/5/2025  10:58 a. m.         305152 FirewallControlPanel.dll
-a----       28/2/2025  8:24 a. m.          19968 fixmapi.exe
-a----      13/8/2025  10:55 a. m.         997360 FlightSettings.dll
-a----        1/4/2024  3:22 a. m.          29528 fltLib.dll
-a----       28/2/2025  8:24 a. m.          26112 fltMC.exe
-a----      18/5/2025  10:57 a. m.         102856 fmifs.dll
-a----        1/4/2024  3:22 a. m.         167936 fms.dll
-a----        1/4/2024  3:22 a. m.         110592 Fondue.exe
-a----      13/8/2025  10:55 a. m.         911360 fontext.dll
-a----      13/8/2025  10:55 a. m.          50688 FontGlyphAnimator.dll
-a----       28/2/2025  8:24 a. m.         103424 fontsub.dll
-a----        1/4/2024  3:22 a. m.         116736 fontview.exe
-a----        1/4/2024  3:22 a. m.          41472 forfiles.exe
-a----        1/4/2024  3:22 a. m.          42496 format.com
-a----        1/4/2024  3:22 a. m.          37888 fpb.rs
-a----        1/4/2024  3:22 a. m.          97280 fphc.dll
-a----        1/4/2024  3:22 a. m.         199168 framedyn.dll
-a----      17/6/2025  10:27 a. m.         240640 framedynos.dll
-a----      13/8/2025  10:55 a. m.         564736 FrameServerClient.dll
-a----      13/8/2025  10:55 a. m.         286720 FrameServerMonitorClient.dll
-a----        1/4/2024  3:22 a. m.          69632 frprov.dll
-a----        1/4/2024  3:22 a. m.         144909 fsmgmt.msc
-a----      17/6/2025  10:26 a. m.         134656 fsquirt.exe
-a----      13/8/2025  10:55 a. m.         458240 fstx.dll
-a----        1/4/2024  3:22 a. m.         203696 fsutil.exe
-a----      13/8/2025  10:55 a. m.          27648 fsutilext.dll
-a----       28/2/2025  8:24 a. m.          54784 ftp.exe
-a----      18/5/2025  10:56 a. m.         153600 fundisc.dll
-a----      13/8/2025  10:55 a. m.        1071616 fveapi.dll
-a----      13/8/2025  10:55 a. m.         617472 fveapibase.dll
-a----       28/2/2025  8:24 a. m.          33792 fvecerts.dll
-a----      18/5/2025  10:58 a. m.         230912 fwbase.dll
-a----       28/2/2025  8:24 a. m.          55296 fwcfg.dll
-a----      13/8/2025  10:55 a. m.         333824 fwpolicyiomgr.dll
-a----      13/8/2025  10:55 a. m.         383488 FWPUCLNT.DLL
-a----      18/5/2025  10:57 a. m.         253952 FXSAPI.dll
-a----      18/5/2025  10:57 a. m.         108544 FXSCOM.dll
-a----      18/5/2025  10:57 a. m.         550912 FXSCOMEX.dll
-a----      18/5/2025  10:57 a. m.          65536 FXSEXT32.dll
-a----       28/2/2025  8:24 a. m.         925696 FXSRESM.dll
-a----      18/5/2025  10:57 a. m.         135168 FXSXP32.dll
-a----       28/2/2025  8:24 a. m.          52736 g711codc.ax
-a----       28/2/2025  8:24 a. m.         249856 GameBarPresenceWriter.exe
-a----       28/2/2025  8:24 a. m.          17408 GameBarPresenceWriter.proxy.dll
-a----        1/4/2024  3:22 a. m.          12800 GameChatOverlayExt.dll
-a----       14/3/2025  7:58 p. m.         110592 GameChatTranscription.dll
-a----      13/8/2025  10:55 a. m.         275800 GameInput.dll
-a----      13/8/2025  10:55 a. m.          83456 gamemode.dll
-a----      18/5/2025  10:58 a. m.         967168 GamePanel.exe
-a----       28/2/2025  8:24 a. m.          18944 GamePanelExternalHook.dll
-a----        1/4/2024  3:22 a. m.          20480 gameux.dll
-a----        1/4/2024  3:22 a. m.         123392 gamingtcui.dll
-a----        1/4/2024  3:22 a. m.          24006 gb2312.uce
-a----       28/2/2025  8:24 a. m.         125440 gcdef.dll
-a----      13/8/2025  10:55 a. m.         136952 gdi32.dll
-a----      13/8/2025  10:55 a. m.         982440 gdi32full.dll
-a----      13/8/2025  10:55 a. m.        1551872 GdiPlus.dll
-a----      17/6/2025  10:26 a. m.         115712 genpix.dll
-a----       28/2/2025  8:24 a. m.          64000 Geocommon.dll
-a----      13/8/2025  10:55 a. m.         390656 Geolocation.dll
-a----        1/4/2024  3:22 a. m.          67072 getmac.exe
-a----        1/4/2024  3:22 a. m.           9216 getuname.dll
-a----        1/4/2024  3:22 a. m.         406016 glmf32.dll
-a----      13/8/2025  10:55 a. m.         156160 globinputhost.dll
-a----        1/4/2024  3:22 a. m.         254976 glu32.dll
-a----      18/5/2025  10:58 a. m.          74240 gmsaclient.dll
-a----       31/3/2024  3:23 p. m.         276800 gnsdk_fp.dll
-a----       28/2/2025  8:24 a. m.         120832 gpapi.dll
-a----      13/8/2025  10:55 a. m.         588800 gpedit.dll
-a----       1/4/2024  12:30 p. m.         147439 gpedit.msc
-a----      13/8/2025  10:55 a. m.         668672 gpprefcl.dll
-a----       28/2/2025  8:24 a. m.          32768 gpprnext.dll
-a----      13/8/2025  10:55 a. m.         277504 gpresult.exe
-a----       1/4/2024  12:30 p. m.          44544 gpscript.dll
-a----       1/4/2024  12:30 p. m.          40960 gpscript.exe
-a----        1/4/2024  3:22 a. m.          21504 gptext.dll
-a----       14/3/2025  7:58 p. m.          26624 gpupdate.exe
-a----      13/8/2025  10:55 a. m.         213504 GraphicsCapture.dll
-a----        1/4/2024  3:22 a. m.          17920 grb.rs
-a----        1/4/2024  3:22 a. m.          17920 grpconv.exe
-a----        1/4/2024  3:22 a. m.          68096 hbaapi.dll
-a----        1/4/2024  3:22 a. m.          50688 hcproviders.dll
-a----        1/4/2024  3:22 a. m.          47992 HdcpHandler.dll
-a----        1/4/2024  3:22 a. m.         374272 hdwwiz.cpl
-a----        1/4/2024  3:22 a. m.          59904 hdwwiz.exe
-a----      17/6/2025  10:26 a. m.         296448 HeatCore.dll
-a----        1/4/2024  3:22 a. m.          10240 help.exe
-a----        1/4/2024  3:22 a. m.          55296 HelpPaneProxy.dll
-a----      18/5/2025  10:57 a. m.         166400 hgcpl.dll
-a----       14/3/2025  7:58 p. m.          16896 hh.exe
-a----      13/8/2025  10:55 a. m.         655360 hhctrl.ocx
-a----       14/3/2025  7:58 p. m.          46080 hhsetup.dll
-a----        1/4/2024  3:22 a. m.          27648 hid.dll
-a----        1/4/2024  3:22 a. m.          32768 hidphone.tsp
-a----        8/7/2025  4:26 p. m.          41472 hidserv.dll
-a----      18/5/2025  10:57 a. m.         129536 hlink.dll
-a----      18/5/2025  10:58 a. m.          70144 hmkd.dll
-a----       14/3/2025  7:58 p. m.         422040 hnetcfg.dll
-a----       14/3/2025  7:58 p. m.         230464 HNetCfgClient.dll
-a----        1/4/2024  3:22 a. m.          48640 hnetmon.dll
-a----       28/2/2025  8:24 a. m.          12288 HOSTNAME.EXE
-a----      17/6/2025  10:26 a. m.         110080 HrtfApo.dll
-a----       28/2/2025  8:24 a. m.        2381672 HrtfDspCpu.dll
-a----       28/2/2025  8:24 a. m.         342528 html.iec
-a----      13/8/2025  10:55 a. m.          59976 httpapi.dll
-a----       28/2/2025  8:24 a. m.          36352 htui.dll
-a----      18/5/2025  10:57 a. m.          97224 HvsiManagementApi.dll
-a----        1/4/2024  3:22 a. m.          22016 IA2ComProxy.dll
-a----        1/4/2024  3:22 a. m.         197632 iac25_32.ax
-a----       28/2/2025  8:24 a. m.          31232 ias.dll
-a----       28/2/2025  8:24 a. m.          75776 iasacct.dll
-a----        1/4/2024  3:22 a. m.          61952 iasads.dll
-a----        1/4/2024  3:22 a. m.          64512 iasdatastore.dll
-a----       28/2/2025  8:24 a. m.          84992 iashlpr.dll
-a----        1/4/2024  3:22 a. m.         606000 IasMigPlugin.dll
-a----       28/2/2025  8:24 a. m.         113664 iasnap.dll
-a----       28/2/2025  8:24 a. m.          50688 iaspolcy.dll
-a----       28/2/2025  8:24 a. m.         206848 iasrad.dll
-a----        1/4/2024  3:22 a. m.         140800 iasrecst.dll
-a----       28/2/2025  8:24 a. m.         212992 iassam.dll
-a----        1/4/2024  3:22 a. m.         361984 iassdo.dll
-a----       28/2/2025  8:24 a. m.         154112 iassvcs.dll
-a----       28/2/2025  8:24 a. m.          30720 icacls.exe
-a----        1/4/2024  3:22 a. m.          90624 iccvid.dll
-a----       28/2/2025  8:24 a. m.         232448 icm32.dll
-a----        1/4/2024  3:22 a. m.           2560 icmp.dll
-a----       28/2/2025  8:24 a. m.          22016 icmui.dll
-a----        1/4/2024  3:22 a. m.          12800 IconCodecService.dll
-a----       28/2/2025  8:24 a. m.          79360 icsigd.dll
-a----       28/2/2025  8:24 a. m.          23848 icsunattend.exe
-ar---      18/5/2025  10:57 a. m.        2183816 icu.dll
-ar---       28/2/2025  8:24 a. m.          24576 icuin.dll
-ar---       28/2/2025  8:24 a. m.          29184 icuuc.dll
-a----      18/5/2025  10:57 a. m.         114176 IdCtrls.dll
-a----        1/4/2024  3:22 a. m.          60458 ideograf.uce
-a----        1/4/2024  3:22 a. m.         128512 IDStore.dll
-a----       28/2/2025  8:24 a. m.         124416 IEAdvpack.dll
-a----       28/2/2025  8:24 a. m.         756736 ieapfltr.dll
-a----       28/2/2025  8:24 a. m.         350208 iedkcs32.dll
-a----      13/8/2025  10:55 a. m.        6657536 ieframe.dll
-a----      17/6/2025  10:26 a. m.          65536 iemigplugin.dll
-a----       28/2/2025  8:24 a. m.         128512 iepeers.dll
-a----      18/5/2025  10:57 a. m.         289792 ieproxy.dll
-a----        1/4/2024  3:22 a. m.          37888 IEProxyDesktop.dll
-a----       28/2/2025  8:24 a. m.          41472 iernonce.dll
-a----      13/8/2025  10:55 a. m.        2374408 iertutil.dll
-a----       28/2/2025  8:24 a. m.          72704 iesetup.dll
-a----        1/4/2024  3:22 a. m.          40448 iesysprep.dll
-a----      13/8/2025  10:55 a. m.         542208 ieui.dll
-a----        1/4/2024  3:22 a. m.           3329 ieuinit.inf
-a----        1/4/2024  3:22 a. m.          63488 ieUnatt.exe
-a----      13/8/2025  10:55 a. m.         158720 iexpress.exe
-a----        1/4/2024  3:22 a. m.          27648 ifmon.dll
-a----        1/4/2024  3:22 a. m.         198960 ifsutil.dll
-a----        1/4/2024  3:22 a. m.          14848 ifsutilx.dll
-a----        1/4/2024  3:22 a. m.          34720 imaadp32.acm
-a----      17/6/2025  10:26 a. m.         102864 imagehlp.dll
-a----        8/7/2025  4:26 p. m.           2560 imageres.dll
-a----        1/4/2024  3:22 a. m.           2560 imagesp1.dll
-a----        1/4/2024  3:22 a. m.         118784 imapi.dll
-a----        1/4/2024  3:22 a. m.         429056 imapi2.dll
-a----        1/4/2024  3:22 a. m.         781824 imapi2fs.dll
-a----      18/5/2025  10:57 a. m.          87040 ime_textinputhelpers.dll
-a----       28/2/2025  8:24 a. m.          46080 imgutil.dll
-a----        8/7/2025  4:26 p. m.         145200 imm32.dll
-a----        8/7/2025  4:26 p. m.         205824 IndexedDbLegacy.dll
-a----      13/8/2025  10:55 a. m.         954880 inetcomm.dll
-a----      13/8/2025  10:55 a. m.         482816 inetcpl.cpl
-a----        1/4/2024  3:22 a. m.          54272 inetmib1.dll
-a----       28/2/2025  8:24 a. m.          84992 INETRES.dll
-a----        1/4/2024  3:22 a. m.          12800 InfDefaultInstall.exe
-a----       28/2/2025  8:24 a. m.         229888 InkEd.dll
-a----      17/6/2025  10:27 a. m.         726016 InkObjCore.dll
-a----      13/8/2025  10:55 a. m.         356240 input.dll
-a----      13/8/2025  10:55 a. m.        1514920 InputHost.dll
-a----      13/8/2025  10:55 a. m.         134144 InputInjectionBroker.dll
-a----      13/8/2025  10:55 a. m.         702976 InputSwitch.dll
-a----      17/6/2025  10:26 a. m.          99840 InputSwitchToastHandler.exe
-a----        1/4/2024  3:22 a. m.         101376 inseng.dll
-a----      13/8/2025  10:55 a. m.        2309120 InstallService.dll
-a----      13/8/2025  10:55 a. m.         358400 InstallServiceTasks.dll
-a----      17/6/2025  10:27 a. m.           9216 instnm.exe
-a----      13/8/2025  10:55 a. m.          34314 IntegratedServicesRegionPolicySet.json
-a----        1/4/2024  6:57 p. m.         573640 IntelControlLib32.dll
-a----        1/4/2024  6:57 p. m.         480832 intel_gfx_api-x86.dll
-a----      18/5/2025  10:57 a. m.         186880 intl.cpl
-a----      17/6/2025  10:26 a. m.           2560 iologmsg.dll
-a----      13/8/2025  10:55 a. m.          33792 ipconfig.exe
-a----      13/8/2025  10:55 a. m.         147808 IPHLPAPI.DLL
-a----        1/4/2024  3:22 a. m.          36624 IpNatHlpClient.dll
-a----       28/2/2025  8:24 a. m.           2560 iprop.dll
-a----        8/7/2025  4:26 p. m.           9728 iprtprio.dll
-a----        8/7/2025  4:26 p. m.         528384 iprtrmgr.dll
-a----        1/4/2024  3:22 a. m.         335872 ipsecsnp.dll
-a----       28/2/2025  8:24 a. m.         460800 ipsmsnap.dll
-a----        1/4/2024  3:22 a. m.          11264 ir32_32.dll
-a----        1/4/2024  3:22 a. m.         197632 ir32_32original.dll
-a----        1/4/2024  3:22 a. m.          11776 ir41_32.ax
-a----        1/4/2024  3:22 a. m.         839680 ir41_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qc.dll
-a----        1/4/2024  3:22 a. m.         120320 ir41_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qcx.dll
-a----        1/4/2024  3:22 a. m.         338432 ir41_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          11776 ir50_32.dll
-a----        1/4/2024  3:22 a. m.         746496 ir50_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qc.dll
-a----        1/4/2024  3:22 a. m.         200192 ir50_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qcx.dll
-a----        1/4/2024  3:22 a. m.         183808 ir50_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          42944 iri.dll
-a----        1/4/2024  3:22 a. m.          29184 irprops.cpl
-a----       28/2/2025  8:24 a. m.          44544 iscsicli.exe
-a----       28/2/2025  8:24 a. m.          88064 iscsicpl.dll
-a----       28/2/2025  8:24 a. m.          10752 iscsicpl.exe
-a----       28/2/2025  8:24 a. m.          56320 iscsidsc.dll
-a----       28/2/2025  8:24 a. m.          10240 iscsied.dll
-a----       28/2/2025  8:24 a. m.          29696 iscsium.dll
-a----       28/2/2025  8:24 a. m.          69120 iscsiwmi.dll
-a----       28/2/2025  8:24 a. m.          98304 iscsiwmiv2.dll
-a----       28/2/2025  8:24 a. m.         112640 isoburn.exe
-a----       28/2/2025  8:24 a. m.         162304 itircl.dll
-a----      13/8/2025  10:55 a. m.         206848 itss.dll
-a----        1/4/2024  3:22 a. m.         146944 ivfsrc.ax
-a----        1/4/2024  3:22 a. m.          51712 iyuv_32.dll
-a----        1/4/2024  3:22 a. m.          19456 JavaScriptCollectionAgent.dll
-a----        1/4/2024  2:21 a. m.         273936 JHI.dll
-a----        1/4/2024  3:22 a. m.          51200 joinproviderol.dll
-a----      18/5/2025  10:57 a. m.         165376 joinutil.dll
-a----        1/4/2024  3:22 a. m.          92160 joy.cpl
-a----       28/2/2025  8:24 a. m.         518144 JpMapControl.dll
-a----      13/8/2025  10:55 a. m.         862208 jscript.dll
-a----      13/8/2025  10:55 a. m.        3860480 jscript9.dll
-a----      18/5/2025  10:58 a. m.         589824 jscript9diag.dll
-a----      13/8/2025  10:55 a. m.        4217856 jscript9Legacy.dll
-a----        8/7/2025  4:26 p. m.          15032 jsproxy.dll
-a----        1/4/2024  3:22 a. m.           6948 kanji_1.uce
-a----        1/4/2024  3:22 a. m.           8484 kanji_2.uce
-a----       28/2/2025  8:24 a. m.           7680 kbd101.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101a.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101b.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbd101c.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd103.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbd106.dll
-a----       28/2/2025  8:24 a. m.           7680 kbd106n.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDA1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDA2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDA3.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDADLM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDAL.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDARME.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdarmph.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdarmty.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDARMW.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdax2.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDAZE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZEL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBASH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBENE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBLR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBUG.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBULG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCA.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDCAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCHER.DLL
-a----       28/2/2025  8:24 a. m.          16896 KBDCHERP.DLL
-a----       28/2/2025  8:24 a. m.          10752 KBDCMK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCR.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV2.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDDV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDDZO.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDES.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDEST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDFA.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdfar.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDFC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFI.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDFI1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFR.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNA.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFTHRK.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGAE.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDGEO.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdgeoer.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeome.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdgeooa.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeoqw.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDGKL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGR1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDGRLND.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGTHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHAU.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHAW.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE220.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE319.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDHEB.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdhebl3.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdhebsi.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA3.DLL
-a----       28/2/2025  8:24 a. m.           9728 KBDHEPT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHU1.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdibm02.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDIBO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINASA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINBEN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINDEV.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDINEN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINGUJ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINHIN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINKAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINMAL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINMAR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINPUN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINTAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINTEL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDINUK2.DLL
-a----      18/5/2025  10:57 a. m.           8704 KBDINUK3.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIR.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIT142.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDIULAT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDJAV.DLL
-a----      17/6/2025  10:26 a. m.          14336 KBDJPN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKAZ.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDKHMR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKNI.DLL
-a----      17/6/2025  10:26 a. m.          13824 KBDKOR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKURD.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDKYR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLAO.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdlisub.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdlisus.dll
-a----       28/2/2025  8:24 a. m.           8192 kbdlk41a.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDLT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLV1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDLVST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMACST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMLT47.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMLT48.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMON.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONMO.DLL
-a----      18/5/2025  10:57 a. m.           7168 KBDMONS2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONST.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMYAN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNE.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec95.DLL
-a----       28/2/2025  8:24 a. m.          10240 kbdnecat.DLL
-a----       28/2/2025  8:24 a. m.           8704 kbdnecnt.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDNEPR.DLL
-a----       28/2/2025  8:24 a. m.           6656 kbdnko.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDNO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNO1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNSO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNTL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOGHAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLCH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDPASH.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdphags.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDPL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPL1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDRO.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROPR.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDRU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDRU1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDRUM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSL1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSFI.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSNO.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDSN1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSORA.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSOREX.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSORS1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSORST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSP.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSW.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSW09.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAILE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAJIK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTAT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH0.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH3.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRC.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRD.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTT102.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUQ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTURME.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTZM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDUKX.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDUR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUR1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDURDU.DLL
-a----      17/6/2025  10:26 a. m.           8192 KBDUS.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUSX.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUZB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDVNTC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDWOL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDYAK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYBA.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYCC.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDYCL.DLL
-a----      13/8/2025  10:55 a. m.         145168 kerb3961.dll
-a----      13/8/2025  10:55 a. m.         165376 KerbClientShared.dll
-a----      13/8/2025  10:55 a. m.        1042432 kerberos.dll
-a----      13/8/2025  10:55 a. m.          74968 kernel.appcore.dll
-a----      13/8/2025  10:55 a. m.         683216 kernel32.dll
-a----      13/8/2025  10:55 a. m.        2917264 KernelBase.dll
-a----       1/4/2024  12:30 p. m.          36272 KeyboardFilterCore.dll
-a----       1/4/2024  12:30 p. m.          51632 KeyboardFilterShim.dll
-a----       28/2/2025  8:24 a. m.          60416 KeyCredMgr.dll
-a----       28/2/2025  8:24 a. m.          69632 keyiso.dll
-a----        1/4/2024  3:22 a. m.          47104 keymgr.dll
-a----        1/4/2024  3:22 a. m.          39424 kmddsp.tsp
-a----        1/4/2024  3:22 a. m.          12876 korean.uce
-a----       28/2/2025  8:24 a. m.         276912 ksproxy.ax
-a----       28/2/2025  8:24 a. m.         104392 kstvtune.ax
-a----        1/4/2024  3:22 a. m.          23712 ksuser.dll
-a----       28/2/2025  8:24 a. m.         126896 Kswdmcap.ax
-a----        1/4/2024  3:22 a. m.          67488 ksxbar.ax
-a----        1/4/2024  3:22 a. m.          15872 ktmutil.exe
-a----        1/4/2024  3:22 a. m.          21504 ktmw32.dll
-a----        1/4/2024  3:22 a. m.          64000 l2gpstore.dll
-a----        1/4/2024  3:22 a. m.          62976 l2nacp.dll
-a----       1/4/2024  12:30 p. m.          74752 l3codeca.acm
-a----       1/4/2024  12:30 p. m.         196096 l3codecp.acm
-a----        1/4/2024  3:22 a. m.          15872 label.exe
-a----        8/7/2025  4:26 p. m.         144896 LampArray.dll
-a----      18/5/2025  10:57 a. m.         205112 LanguageOverlayUtil.dll
-a----       1/4/2024  12:30 p. m.           9216 LAPRXY.DLL
-a----      18/5/2025  10:57 a. m.          10752 LaunchTM.exe
-a----        8/7/2025  4:26 p. m.          54272 LaunchWinApp.exe
-a----        1/4/2024  3:22 a. m.         211938 lcphrase.tbl
-a----        1/4/2024  3:22 a. m.          24114 lcptr.tbl
-a----        1/4/2024  6:58 p. m.         738000 libmfxhw32.dll
-a----      20/10/2024  3:58 p. m.        1321016 libomp140.i386.dll
-a----      20/10/2024  3:58 p. m.        1320992 libomp140d.i386.dll
-a----        1/4/2024  6:58 p. m.         668584 libvpl.dll
-a----      13/8/2025  10:55 a. m.         951208 LicenseManager.dll
-a----       28/2/2025  8:24 a. m.          94720 LicenseManagerApi.dll
-a----      18/5/2025  10:58 a. m.         505344 LicensingDiagSpp.dll
-a----      13/8/2025  10:55 a. m.         701840 LicensingWinRT.dll
-a----        1/4/2024  3:22 a. m.          26624 licmgr10.dll
-a----        1/4/2024  3:22 a. m.          25600 linkinfo.dll
-a----       28/2/2025  8:23 a. m.          87552 loadperf.dll
-a----      18/5/2025  10:57 a. m.         861992 locale.nls
-a----       14/3/2025  7:57 p. m.         480768 localsec.dll
-a----        8/7/2025  4:26 p. m.         333312 LocationApi.dll
-a----       28/2/2025  8:24 a. m.          37888 LocationFrameworkInternalPS.dll
-a----       28/2/2025  8:24 a. m.          27456 LocationFrameworkPS.dll
-a----      17/6/2025  10:26 a. m.         332800 LockAppBroker.dll
-a----      17/6/2025  10:26 a. m.         307712 LockScreenData.dll
-a----       28/2/2025  8:24 a. m.          67584 lodctr.exe
-a----       1/4/2024  12:30 p. m.          90112 logagent.exe
-a----       28/2/2025  8:24 a. m.          66560 loghours.dll
-a----        1/4/2024  3:22 a. m.          86016 logman.exe
-a----      17/6/2025  10:27 a. m.         208184 logoncli.dll
-a----       28/2/2025  8:24 a. m.           2560 lpk.dll
-a----      13/8/2025  10:55 a. m.          25088 lsmproxy.dll
-a----      13/8/2025  10:55 a. m.          71680 luiapi.dll
-a----        1/4/2024  3:22 a. m.         144998 lusrmgr.msc
-a----        1/4/2024  3:22 a. m.          40448 lxutil.dll
-a----        1/4/2024  3:22 a. m.           2560 lz32.dll
-a----        1/4/2024  3:22 a. m.           9926 l_intl.nls
-a----        1/4/2024  3:22 a. m.          44544 Magnification.dll
-a----      13/8/2025  10:55 a. m.         751104 Magnify.exe
-a----       28/2/2025  8:24 a. m.          60928 main.cpl
-a----        1/4/2024  3:22 a. m.          69632 makecab.exe
-a----       28/2/2025  8:24 a. m.         441344 MapConfiguration.dll
-a----       28/2/2025  8:24 a. m.         181248 MapControlCore.dll
-a----       28/2/2025  8:24 a. m.           2560 MapControlStringsRes.dll
-a----       28/2/2025  8:24 a. m.        1912320 MapGeocoder.dll
-a----        8/7/2025  4:26 p. m.         138752 mapi32.dll
-a----        8/7/2025  4:26 p. m.         138752 mapistub.dll
-a----      13/8/2025  10:55 a. m.        2424320 MapRouter.dll
-a----       28/2/2025  8:24 a. m.          99328 MapsBtSvc.dll
-a----       28/2/2025  8:24 a. m.         160688 mavinject.exe
-a----      13/8/2025  10:55 a. m.         508928 MbaeApi.dll
-a----        8/7/2025  4:26 p. m.         921600 MbaeApiPublic.dll
-a----      18/5/2025  10:58 a. m.         477696 mbsmsapi.dll
-a----        1/4/2024  3:22 a. m.          71168 mbussdapi.dll
-a----      18/5/2025  10:58 a. m.          96768 mcbuilder.exe
-a----      31/3/2024  12:45 p. m.         147456 MCCSEngineShared.dll
-a----       28/2/2025  8:24 a. m.          86016 mciavi32.dll
-a----        1/4/2024  3:22 a. m.          41984 mcicda.dll
-a----        1/4/2024  3:22 a. m.          41984 mciqtz32.dll
-a----        1/4/2024  3:22 a. m.          25088 mciseq.dll
-a----        1/4/2024  3:22 a. m.          25600 mciwave.dll
-a----       28/2/2025  8:24 a. m.         923648 MCRecvSrc.dll
-a----        1/4/2024  3:22 a. m.          62464 mdminst.dll
-a----       14/3/2025  7:57 p. m.          34304 mdmlocalmanagement.dll
-a----      13/8/2025  10:55 a. m.         446464 mdmregistration.dll
-a----      17/6/2025  10:26 a. m.         857088 MessagingDataModel2.dll
-a----       16/9/2025  5:21 p. m.             71 MeWMIProv.log
-a----      13/8/2025  10:55 a. m.         499464 mf.dll
-a----      18/5/2025  10:57 a. m.          80896 mf3216.dll
-a----      18/5/2025  10:58 a. m.        1437464 mfAACEnc.dll
-a----      13/8/2025  10:55 a. m.        1316080 mfasfsrcsnk.dll
-a----        8/7/2025  4:26 p. m.         905992 mfaudiocnv.dll
-a----       11/6/2025  5:25 a. m.        4853888 mfc140.dll
-a----       11/6/2025  5:25 a. m.          51360 mfc140chs.dll
-a----       11/6/2025  5:25 a. m.          51280 mfc140cht.dll
-a----      20/10/2024  3:58 p. m.        9073208 mfc140d.dll
-a----       11/6/2025  5:25 a. m.          79984 mfc140deu.dll
-a----       11/6/2025  5:25 a. m.          70280 mfc140enu.dll
-a----       11/6/2025  5:25 a. m.          78976 mfc140esn.dll
-a----       11/6/2025  5:25 a. m.          79976 mfc140fra.dll
-a----       11/6/2025  5:25 a. m.          77936 mfc140ita.dll
-a----       11/6/2025  5:25 a. m.          59008 mfc140jpn.dll
-a----       11/6/2025  5:25 a. m.          58496 mfc140kor.dll
-a----       11/6/2025  5:25 a. m.          75912 mfc140rus.dll
-a----       11/6/2025  5:25 a. m.        4880464 mfc140u.dll
-a----      20/10/2024  3:58 p. m.        9145912 mfc140ud.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40u.dll
-a----      17/6/2025  10:26 a. m.        1265664 mfc42.dll
-a----      17/6/2025  10:26 a. m.        1185280 mfc42u.dll
-a----      13/8/2025  10:55 a. m.         678696 MFCaptureEngine.dll
-a----       11/6/2025  5:25 a. m.          87152 mfcm140.dll
-a----      20/10/2024  3:58 p. m.          99384 mfcm140d.dll
-a----       11/6/2025  5:25 a. m.          87120 mfcm140u.dll
-a----      20/10/2024  3:58 p. m.          98888 mfcm140ud.dll
-a----      13/8/2025  10:55 a. m.        3785512 mfcore.dll
-a----        1/4/2024  3:22 a. m.          29696 mfcsubs.dll
-a----      17/6/2025  10:26 a. m.         788288 mfds.dll
-a----      17/6/2025  10:26 a. m.         220672 MFDshowReverseBridge.dll
-a----       28/2/2025  8:24 a. m.         176640 mfdvdec.dll
-a----      18/5/2025  10:58 a. m.          70656 mferror.dll
-a----      18/5/2025  10:58 a. m.          46592 mfh263enc.dll
-a----        8/7/2025  4:26 p. m.         557568 mfh264enc.dll
-a----      13/8/2025  10:55 a. m.         209920 mfksproxy.dll
-a----      13/8/2025  10:55 a. m.        3811328 MFMediaEngine.dll
-a----      13/8/2025  10:55 a. m.         367616 mfmjpegdec.dll
-a----      13/8/2025  10:55 a. m.         884736 mfmkvsrcsnk.dll
-a----      17/6/2025  10:26 a. m.        1975168 mfmp4srcsnk.dll
-a----      13/8/2025  10:55 a. m.         999976 mfmpeg2srcsnk.dll
-a----       28/2/2025  8:24 a. m.         935456 mfnetcore.dll
-a----       28/2/2025  8:24 a. m.        1278288 mfnetsrc.dll
-a----       1/4/2024  12:30 p. m.        1087680 mfperfhelper.dll
-a----      13/8/2025  10:55 a. m.        1744808 mfplat.dll
-a----      13/8/2025  10:55 a. m.         523800 MFPlay.dll
-a----       28/2/2025  8:24 a. m.          44520 mfpmp.exe
-a----       28/2/2025  8:24 a. m.         113200 mfps.dll
-a----      13/8/2025  10:55 a. m.         769616 mfreadwrite.dll
-a----      13/8/2025  10:55 a. m.         549048 mfsensorgroup.dll
-a----      17/6/2025  10:26 a. m.        1451408 mfsrcsnk.dll
-a----      13/8/2025  10:55 a. m.        1369272 mfsvr.dll
-a----       1/4/2024  12:30 p. m.         352176 mftranscode.dll
-a----       1/4/2024  12:30 p. m.          87176 mfvdsp.dll
-a----       1/4/2024  12:30 p. m.          40960 mfvfw.dll
-a----       28/2/2025  8:24 a. m.         243712 MFWMAAEC.DLL
-a----        1/4/2024  6:55 p. m.       20707960 mfxplugin32_hw.dll
-a----        1/4/2024  3:22 a. m.          19456 mgmtapi.dll
-a----        1/4/2024  3:22 a. m.         103936 mi.dll
-a----        1/4/2024  3:22 a. m.          74240 mibincodec.dll
-a----      13/8/2025  10:54 a. m.         163840 Microsoft.Bluetooth.Proxy.dll
-a----      13/8/2025  10:55 a. m.         600064 Microsoft.Internal.FrameworkUdk.System.dll
-a----        1/4/2024  3:22 a. m.          74392 Microsoft.Internal.WarpPal.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Management.Infrastructure.Native.Unmanaged.dll
-a----      13/8/2025  10:55 a. m.        1513856 Microsoft.Uev.AppAgent.dll
-a----       28/2/2025  8:24 a. m.          51200 Microsoft.Uev.Office2010CustomActions.dll
-a----      13/8/2025  10:55 a. m.         399360 Microsoft.Uev.Office2013CustomActions.dll
-a----        1/4/2024  3:22 a. m.          15360 Microsoft.Windows.Storage.Core.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Windows.Storage.StorageBusCache.dll
-a----        8/7/2025  4:27 p. m.         240640 MicrosoftAccountTokenProvider.dll
-a----      13/8/2025  10:55 a. m.         469504 MicrosoftAccountWAMExtension.dll
-a----       28/2/2025  8:23 a. m.          21504 midimap.dll
-a----        1/4/2024  3:22 a. m.         102832 migisol.dll
-a----       28/2/2025  8:24 a. m.         183296 miguiresource.dll
-a----        1/4/2024  3:22 a. m.          62464 mimefilt.dll
-a----        1/4/2024  3:22 a. m.         120832 mimofcodec.dll
-a----        1/4/2024  3:22 a. m.          18944 MinstoreEvents.dll
-a----      18/5/2025  10:58 a. m.         913920 MiracastReceiver.dll
-a----      18/5/2025  10:58 a. m.          76288 MiracastReceiverExt.dll
-a----        1/4/2024  3:22 a. m.          33792 MirrorDrvCompat.dll
-a----      13/8/2025  10:55 a. m.        2972064 mispace.dll
-a----        1/4/2024  3:22 a. m.          78336 MitigationConfiguration.dll
-a----       14/3/2025  7:58 p. m.         188416 miutils.dll
-a----        1/4/2024  3:22 a. m.         673088 mlang.dat
-a----        1/4/2024  3:22 a. m.         203264 mlang.dll
-a----      13/8/2025  10:55 a. m.        1542656 mmc.exe
-a----        1/4/2024  3:24 a. m.           3103 mmc.exe.config
-a----        8/7/2025  4:26 p. m.         154624 mmcbase.dll
-a----      13/8/2025  10:55 a. m.        1789440 mmcndmgr.dll
-a----        8/7/2025  4:26 p. m.         120832 mmcshext.dll
-a----      13/8/2025  10:55 a. m.         527920 MMDevAPI.dll
-a----       28/2/2025  8:24 a. m.        1390080 mmgaclient.dll
-a----        1/4/2024  3:22 a. m.          52736 mmgaproxystub.dll
-a----       28/2/2025  8:24 a. m.        1065984 mmgaserver.exe
-a----        1/4/2024  3:22 a. m.           3584 mmres.dll
-a----      18/5/2025  10:58 a. m.         301568 mmsys.cpl
-a----      18/5/2025  10:57 a. m.          82944 mobilenetworking.dll
-a----        1/4/2024  3:22 a. m.          97280 mobsync.exe
-a----        1/4/2024  3:22 a. m.          27648 mode.com
-a----       28/2/2025  8:24 a. m.         171520 modemui.dll
-a----        1/4/2024  3:22 a. m.          25088 more.com
-a----        1/4/2024  3:22 a. m.           2560 moricons.dll
-a----       28/2/2025  8:24 a. m.          88576 MosHostClient.dll
-a----      17/6/2025  10:26 a. m.          91136 MosStorage.dll
-a----        1/4/2024  3:22 a. m.          15872 mountvol.exe
-a----      17/6/2025  10:26 a. m.          96648 MP3DMOD.DLL
-a----       1/4/2024  12:30 p. m.         272128 MP43DECD.DLL
-a----        8/7/2025  4:26 p. m.         352288 MP4SDECD.DLL
-a----      17/6/2025  10:27 a. m.          80816 Mpeg2Data.ax
-a----       28/2/2025  8:24 a. m.          79304 MpeHttpExt.dll
-a----       28/2/2025  8:24 a. m.         229808 mpg2splt.ax
-a----       28/2/2025  8:24 a. m.         273288 MPG4DECD.DLL
-a----       28/2/2025  8:24 a. m.          95136 mpr.dll
-a----      13/8/2025  10:55 a. m.         458752 mprapi.dll
-a----        8/7/2025  4:26 p. m.         748544 mprddm.dll
-a----        8/7/2025  4:26 p. m.         411648 mprdim.dll
-a----        1/4/2024  3:22 a. m.          13312 mprext.dll
-a----       28/2/2025  8:24 a. m.         115712 mprmsg.dll
-a----       28/2/2025  8:24 a. m.          14848 MRINFO.EXE
-a----      13/8/2025  10:55 a. m.         921504 MrmCoreR.dll
-a----      13/8/2025  10:55 a. m.         330112 MrmDeploy.dll
-a----      13/8/2025  10:55 a. m.         651776 MrmIndexer.dll
-a----        1/4/2024  3:22 a. m.          15360 mrt100.dll
-a----        1/4/2024  3:22 a. m.          16896 mrt_map.dll
-a----        1/4/2024  3:22 a. m.          50688 ms3dthumbnailprovider.dll
-a----      18/5/2025  10:58 a. m.         121344 msaatext.dll
-a----      17/6/2025  10:26 a. m.         204800 MSAC3ENC.DLL
-a----       28/2/2025  8:23 a. m.          97704 msacm32.dll
-a----       28/2/2025  8:24 a. m.          28160 msacm32.drv
-a----        1/4/2024  3:22 a. m.          34048 msadp32.acm
-a----        1/4/2024  3:22 a. m.           2560 msafd.dll
-a----       1/4/2024  12:30 p. m.          51200 MSAlacDecoder.dll
-a----       1/4/2024  12:30 p. m.          57344 MSAlacEncoder.dll
-a----       1/4/2024  12:30 p. m.         136704 MSAMRNBDecoder.dll
-a----       1/4/2024  12:30 p. m.         215040 MSAMRNBEncoder.dll
-a----       1/4/2024  12:30 p. m.          26112 MSAMRNBSink.dll
-a----       1/4/2024  12:30 p. m.          99840 MSAMRNBSource.dll
-a----      13/8/2025  10:55 a. m.          52256 msasn1.dll
-a----      13/8/2025  10:55 a. m.         866192 MSAudDecMFT.dll
-a----        8/7/2025  4:26 p. m.         155648 msaudite.dll
-a----        1/4/2024  3:22 a. m.          34816 msauserext.dll
-a----      18/5/2025  10:58 a. m.         273920 mscandui.dll
-a----        1/4/2024  3:22 a. m.          12288 mscat32.dll
-a----       28/2/2025  8:25 a. m.         235520 msclmd.dll
-a----      13/8/2025  10:55 a. m.         680824 mscms.dll
-a----      18/5/2025  10:58 a. m.         327168 mscoree.dll
-a----        1/4/2024  3:22 a. m.          19968 mscorier.dll
-a----        1/4/2024  3:22 a. m.          83848 mscories.dll
-a----        1/4/2024  3:22 a. m.           2560 mscpx32r.dLL
-a----        1/4/2024  3:22 a. m.          14848 mscpxl32.dLL
-a----      13/8/2025  10:55 a. m.        1159040 msctf.dll
-a----        1/4/2024  3:22 a. m.           9216 msctfime.ime
-a----      18/5/2025  10:58 a. m.          71168 MsCtfMonitor.dll
-a----      18/5/2025  10:58 a. m.          70144 msctfp.dll
-a----      18/5/2025  10:58 a. m.         118784 msctfui.dll
-a----      18/5/2025  10:58 a. m.         689152 msctfuimanager.dll
-a----        1/4/2024  3:22 a. m.         152064 msdadiag.dll
-a----       28/2/2025  8:23 a. m.         137728 msdart.dll
-a----        1/4/2024  3:22 a. m.           5120 msdatsrc.tlb
-a----       28/2/2025  8:24 a. m.         459056 msdelta.dll
-a----        1/4/2024  3:22 a. m.          33000 msdmo.dll
-a----        1/4/2024  3:22 a. m.         450048 msdrm.dll
-a----       28/2/2025  8:24 a. m.         440320 msdt.exe
-a----      13/8/2025  10:55 a. m.         811008 msdtcprx.dll
-a----      13/8/2025  10:55 a. m.          13312 msdtcspoffln.dll
-a----      13/8/2025  10:55 a. m.         335872 msdtcuiu.dll
-a----        1/4/2024  3:22 a. m.          22528 msdtcVSp1res.dll
-a----      17/6/2025  10:27 a. m.          79800 MSDvbNP.ax
-a----      17/6/2025  10:26 a. m.           5632 msdxm.ocx
-a----       31/3/2024  3:29 p. m.          44032 msdxm.tlb
-a----        1/4/2024  3:22 a. m.         409600 msexch40.dll
-a----        1/4/2024  3:22 a. m.         343040 msexcl40.dll
-a----       28/2/2025  8:24 a. m.         683008 msfeeds.dll
-a----       28/2/2025  8:24 a. m.          68096 msfeedsbs.dll
-a----        1/4/2024  3:22 a. m.          13824 msfeedssync.exe
-a----       28/2/2025  8:24 a. m.         391168 MSFlacDecoder.dll
-a----       28/2/2025  8:24 a. m.         282624 MSFlacEncoder.dll
-a----      13/8/2025  10:55 a. m.        2883072 msftedit.dll
-a----        1/4/2024  3:22 a. m.          26400 msg711.acm
-a----       28/2/2025  8:24 a. m.          39376 msgsm32.acm
-a----       28/2/2025  8:24 a. m.          13312 mshta.exe
-a----      13/8/2025  10:55 a. m.       18721280 mshtml.dll
-a----       14/3/2025  7:58 p. m.        2755584 mshtml.tlb
-a----        1/4/2024  3:22 a. m.          64000 MshtmlDac.dll
-a----       28/2/2025  8:24 a. m.          80896 mshtmled.dll
-a----      17/6/2025  10:26 a. m.          49152 mshtmler.dll
-a----      13/8/2025  10:55 a. m.        2882448 msi.dll
-a----        1/4/2024  3:22 a. m.          15872 msidcrl40.dll
-a----       28/2/2025  8:23 a. m.          52736 msident.dll
-a----        1/4/2024  3:22 a. m.           9728 msidle.dll
-a----        1/4/2024  3:22 a. m.           5120 msidntld.dll
-a----      17/6/2025  10:26 a. m.         278016 msieftp.dll
-a----       28/2/2025  8:24 a. m.         145920 msiexec.exe
-a----      13/8/2025  10:55 a. m.         473088 msihnd.dll
-a----      18/5/2025  10:57 a. m.          17920 msiltcfg.dll
-a----       28/2/2025  8:24 a. m.           7168 msimg32.dll
-a----      13/8/2025  10:55 a. m.          26112 msimsg.dll
-a----        1/4/2024  3:22 a. m.          38400 msimtf.dll
-a----      13/8/2025  10:55 a. m.         348672 msinfo32.exe
-a----      18/5/2025  10:57 a. m.          55296 msisip.dll
-a----      13/8/2025  10:55 a. m.         205312 msIso.dll
-a----        1/4/2024  3:22 a. m.          10240 msiwer.dll
-a----        1/4/2024  3:22 a. m.        1318912 msjet40.dll
-a----        1/4/2024  3:22 a. m.         518144 msjetoledb40.dll
-a----        1/4/2024  3:22 a. m.           8704 msjint40.dll
-a----        1/4/2024  3:22 a. m.          83968 msjter40.dll
-a----        1/4/2024  3:22 a. m.         290816 msjtes40.dll
-a----      18/5/2025  10:58 a. m.         172032 mskeyprotcli.dll
-a----       28/2/2025  8:24 a. m.          52736 mskeyprotect.dll
-a----        1/4/2024  3:22 a. m.         164352 msls31.dll
-a----        1/4/2024  3:22 a. m.         241664 msltus40.dll
-a----        8/7/2025  4:26 p. m.         883272 msmpeg2ac3dec.dll
-a----      13/8/2025  10:55 a. m.         586752 msmpeg2adec.dll
-a----        8/7/2025  4:26 p. m.         780288 MSMPEG2ENC.DLL
-a----      13/8/2025  10:55 a. m.        2702360 msmpeg2vdec.dll
-a----      17/6/2025  10:27 a. m.         223176 MSNP.ax
-a----        8/7/2025  4:26 p. m.          64000 msobjs.dll
-a----      24/7/2019  10:43 a. m.          79736 msodbcdiag17.dll
-a----      24/7/2019  10:44 a. m.        1665400 msodbcsql17.dll
-a----       28/2/2025  8:24 a. m.          98816 msoert2.dll
-a----       28/6/2022  8:52 p. m.        2308096 msoledbsql.dll
-a----       1/4/2024  12:30 p. m.         150016 MSOpusDecoder.dll
-a----        1/4/2024  3:22 a. m.           2560 msorc32r.dll
-a----        1/4/2024  3:22 a. m.         162816 msorcl32.dll
-a----       28/2/2025  8:24 a. m.          48432 mspatcha.dll
-a----       28/2/2025  8:24 a. m.          67584 mspatchc.dll
-a----        1/4/2024  3:22 a. m.         377344 mspbde40.dll
-a----      13/8/2025  10:55 a. m.        1498624 MSPhotography.dll
-a----       28/2/2025  8:24 a. m.          48128 msports.dll
-a----      17/6/2025  10:26 a. m.          77312 msra.exe
-a----       28/2/2025  8:24 a. m.           7680 MsraLegacy.tlb
-a----       28/2/2025  8:24 a. m.          10752 msrating.dll
-a----        1/4/2024  3:22 a. m.         314368 msrd2x40.dll
-a----        1/4/2024  3:22 a. m.         354304 msrd3x40.dll
-a----        1/4/2024  3:22 a. m.         152064 msrdc.dll
-a----        1/4/2024  3:22 a. m.          52224 MsRdpWebAccess.dll
-a----        1/4/2024  3:22 a. m.         616960 msrepl40.dll
-a----       28/2/2025  8:24 a. m.          17408 msrle32.dll
-a----      13/8/2025  10:55 a. m.         119808 msscntrs.dll
-a----        1/4/2024  3:22 a. m.         103936 msscript.ocx
-a----      18/5/2025  10:58 a. m.          83968 mssign32.dll
-a----        1/4/2024  3:22 a. m.           9728 mssip32.dll
-a----      13/8/2025  10:55 a. m.          98816 mssitlb.dll
-a----      13/8/2025  10:55 a. m.        1081344 MsSpellCheckingFacility.dll
-a----      13/8/2025  10:55 a. m.         202752 mssph.dll
-a----      13/8/2025  10:55 a. m.          59904 mssprxy.dll
-a----      13/8/2025  10:55 a. m.        2579456 mssrch.dll
-a----      13/8/2025  10:55 a. m.         306176 mssvp.dll
-a----        1/4/2024  3:22 a. m.         117248 mstask.dll
-a----        1/4/2024  3:22 a. m.         273920 mstext40.dll
-a----      13/8/2025  10:55 a. m.        1214464 mstsc.exe
-a----      13/8/2025  10:55 a. m.        8334848 mstscax.dll
-a----      18/5/2025  10:58 a. m.         228352 msutb.dll
-a----      13/8/2025  10:55 a. m.         519040 msv1_0.dll
-a----        1/4/2024  3:22 a. m.        1436032 msvbvm60.dll
-a----       14/3/2025  7:58 p. m.          66048 msvcirt.dll
-a----       18/3/2010  8:15 a. m.         421200 msvcp100.dll
-a----       26/7/2012  6:08 p. m.         534480 msvcp110.dll
-a----        1/4/2024  3:22 a. m.         425552 msvcp110_win.dll
-a----       5/10/2013  1:38 a. m.         455328 msvcp120.dll
-a----        1/4/2024  3:22 a. m.         485576 msvcp120_clr0400.dll
-a----       11/6/2025  5:25 a. m.         447616 msvcp140.dll
-a----      20/10/2024  3:58 p. m.         721976 msvcp140d.dll
-a----      20/10/2024  3:58 p. m.          90168 msvcp140d_atomic_wait.dll
-a----      20/10/2024  3:58 p. m.          22088 msvcp140d_codecvt_ids.dll
-a----       11/6/2025  5:25 a. m.          33896 msvcp140_1.dll
-a----      20/10/2024  3:58 p. m.          25656 msvcp140_1d.dll
-a----       11/6/2025  5:25 a. m.         294992 msvcp140_2.dll
-a----      20/10/2024  3:58 p. m.         295992 msvcp140_2d.dll
-a----       11/6/2025  5:25 a. m.          47240 msvcp140_atomic_wait.dll
-a----        1/4/2024  3:22 a. m.         439200 msvcp140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          30824 msvcp140_codecvt_ids.dll
-a----        1/4/2024  3:22 a. m.         467456 msvcp60.dll
-a----      13/8/2025  10:55 a. m.         505736 msvcp_win.dll
-a----       18/3/2010  8:15 a. m.         770384 msvcr100.dll
-a----        1/4/2024  3:22 a. m.          12704 msvcr100_clr0400.dll
-a----       26/7/2012  6:08 p. m.         862664 msvcr110.dll
-a----       5/10/2013  1:38 a. m.         970912 msvcr120.dll
-a----        1/4/2024  3:22 a. m.         987840 msvcr120_clr0400.dll
-a----      13/8/2025  10:55 a. m.         809408 msvcrt.dll
-a----        1/4/2024  3:22 a. m.         253952 msvcrt20.dll
-a----        1/4/2024  3:22 a. m.          60928 msvcrt40.dll
-a----        1/4/2024  3:22 a. m.         128512 msvfw32.dll
-a----       28/2/2025  8:24 a. m.          37888 msvidc32.dll
-a----      18/5/2025  10:58 a. m.        2192384 MSVidCtl.dll
-a----       28/2/2025  8:24 a. m.         585208 MSVideoDSP.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVP9DEC.dll
-a----      13/8/2025  10:55 a. m.        1153344 msvproc.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVPXENC.dll
-a----       14/3/2025  7:58 p. m.         209240 MSWB7.dll
-a----        1/4/2024  3:22 a. m.         866816 mswdat10.dll
-a----       1/4/2024  12:30 p. m.         346112 mswmdm.dll
-a----      13/8/2025  10:55 a. m.         327584 mswsock.dll
-a----        1/4/2024  3:22 a. m.         640512 mswstr10.dll
-a----        1/4/2024  3:22 a. m.         476672 msxbde40.dll
-a----      18/5/2025  10:58 a. m.        1371648 msxml3.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml3r.dll
-a----      18/5/2025  10:58 a. m.        1820784 msxml6.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml6r.dll
-a----        1/4/2024  3:22 a. m.          26624 msyuv.dll
-a----      13/8/2025  10:55 a. m.         223648 MTF.dll
-a----       28/2/2025  8:24 a. m.         125440 mtstocom.exe
-a----      13/8/2025  10:55 a. m.         440832 mtxclu.dll
-a----        1/4/2024  3:22 a. m.          26112 mtxdm.dll
-a----        1/4/2024  3:22 a. m.           8704 mtxex.dll
-a----        1/4/2024  3:22 a. m.          30720 mtxlegih.dll
-a----      17/6/2025  10:26 a. m.         147456 mtxoci.dll
-a----       28/2/2025  8:24 a. m.          15872 muifontsetup.dll
-a----      18/5/2025  10:57 a. m.          72704 MuiUnattend.exe
-a----       28/2/2025  8:24 a. m.          91648 mycomput.dll
-a----        1/4/2024  3:22 a. m.          44032 mydocs.dll
-a----      13/8/2025  10:55 a. m.          55192 NAPCRYPT.DLL
-a----        1/4/2024  3:22 a. m.          69272 NapiNSP.dll
-a----      18/5/2025  10:58 a. m.         839680 NaturalLanguage6.dll
-a----       1/4/2024  12:30 p. m.          20480 NcaApi.dll
-a----        1/4/2024  3:22 a. m.          21504 NcdProp.dll
-a----        1/4/2024  3:22 a. m.          39936 nci.dll
-a----      17/6/2025  10:27 a. m.          60928 ncobjapi.dll
-a----        1/4/2024  3:22 a. m.         100864 ncpa.cpl
-a----      13/8/2025  10:55 a. m.         154016 ncrypt.dll
-a----      13/8/2025  10:55 a. m.         434688 ncryptprov.dll
-a----       28/2/2025  8:24 a. m.         124016 ncryptsslp.dll
-a----       28/2/2025  8:24 a. m.          66048 ndadmin.exe
-a----        1/4/2024  3:22 a. m.          10752 nddeapi.dll
-a----      13/8/2025  10:55 a. m.         301568 ndfapi.dll
-a----        1/4/2024  3:22 a. m.          36864 ndfetw.dll
-a----        1/4/2024  3:22 a. m.            565 NdfEventView.xml
-a----        1/4/2024  3:22 a. m.          86016 ndfhcdiscovery.dll
-a----        1/4/2024  3:22 a. m.          20992 ndproxystub.dll
-a----        8/7/2025  4:26 p. m.         128512 negoexts.dll
-a----      17/6/2025  10:26 a. m.          50688 net.exe
-a----        1/4/2024  3:22 a. m.         143872 net1.exe
-a----        1/4/2024  3:22 a. m.          75928 netapi32.dll
-a----        1/4/2024  3:22 a. m.          16384 netbios.dll
-a----        1/4/2024  3:22 a. m.          23552 netbtugc.exe
-a----       28/2/2025  8:24 a. m.         181760 netcenter.dll
-a----        1/4/2024  3:22 a. m.          67072 NetCfgNotifyObjectHost.exe
-a----        1/4/2024  3:22 a. m.          88480 netcfgx.dll
-a----        1/4/2024  3:22 a. m.         255488 netdiagfx.dll
-a----       28/2/2025  8:24 a. m.          88064 NetDriverInstall.dll
-a----      17/6/2025  10:26 a. m.          20480 netevent.dll
-a----      18/5/2025  10:58 a. m.          94720 netfxperf.dll
-a----      17/6/2025  10:26 a. m.           2560 neth.dll
-a----        8/7/2025  4:26 p. m.         137728 netid.dll
-a----      13/8/2025  10:55 a. m.         179712 netiohlp.dll
-a----       28/2/2025  8:24 a. m.          29184 netiougc.exe
-a----       28/2/2025  8:23 a. m.         158720 netjoin.dll
-a----      13/8/2025  10:55 a. m.         862208 netlogon.dll
-a----      17/6/2025  10:26 a. m.           2560 netmsg.dll
-a----      17/6/2025  10:26 a. m.         207872 netplwiz.dll
-a----       28/2/2025  8:23 a. m.          38400 Netplwiz.exe
-a----        8/7/2025  4:26 p. m.         354816 netprofm.dll
-a----        1/4/2024  3:22 a. m.          55296 netprovfw.dll
-a----        1/4/2024  3:22 a. m.          57856 netprovisionsp.dll
-a----      13/8/2025  10:55 a. m.         171392 NetSetupApi.dll
-a----      13/8/2025  10:55 a. m.         650624 NetSetupEngine.dll
-a----      17/6/2025  10:26 a. m.         405504 NetSetupShim.dll
-a----      13/8/2025  10:55 a. m.          87040 netsh.exe
-a----      18/5/2025  10:58 a. m.         463872 netshell.dll
-a----      13/8/2025  10:55 a. m.          38912 NETSTAT.EXE
-a----      13/8/2025  10:55 a. m.         464384 nettrace.dll
-a----      13/8/2025  10:55 a. m.         137960 nettracehelper.dll
-a----       28/2/2025  8:24 a. m.          39328 netutils.dll
-a----      18/5/2025  10:57 a. m.         113152 NetworkCollectionAgent.dll
-a----        1/4/2024  3:22 a. m.          70144 networkexplorer.dll
-a----      31/3/2024  12:46 p. m.         107520 networkhelper.dll
-a----        1/4/2024  3:22 a. m.          52736 networkitemfactory.dll
-a----      13/8/2025  10:55 a. m.         267264 newdev.dll
-a----       28/2/2025  8:24 a. m.          68096 newdev.exe
-a----      13/8/2025  10:55 a. m.         614912 ngccredprov.dll
-a----      18/5/2025  10:58 a. m.         176640 ngckeyenum.dll
-a----      13/8/2025  10:55 a. m.         155136 ngcksp.dll
-a----        1/4/2024  3:22 a. m.          64512 ngclocal.dll
-a----      13/8/2025  10:55 a. m.         397312 ngcutils.dll
-a----      13/8/2025  10:55 a. m.         382464 ninput.dll
-a----      13/8/2025  10:55 a. m.          24064 nlaapi.dll
-a----      13/8/2025  10:55 a. m.         127488 nlansp_c.dll
-a----      13/8/2025  10:55 a. m.         199064 nlhtml.dll
-a----       28/2/2025  8:23 a. m.         158208 nlmgp.dll
-a----      13/8/2025  10:55 a. m.          19456 nlmproxy.dll
-a----      13/8/2025  10:55 a. m.          17920 nlmsprep.dll
-a----        8/7/2025  4:26 p. m.          94592 nlsbres.dll
-a----        1/4/2024  3:22 a. m.        1541120 NlsData0000.dll
-a----      18/5/2025  10:58 a. m.        9604096 NlsData000a.dll
-a----       28/2/2025  8:24 a. m.          10752 Nlsdl.dll
-a----      18/5/2025  10:58 a. m.         185344 NmaDirect.dll
-a----        1/4/2024  3:24 a. m.            741 NOISE.DAT
-a----      18/5/2025  10:58 a. m.          79872 noise.dll
-a----        1/4/2024  3:22 a. m.           5120 normaliz.dll
-a----      18/5/2025  10:58 a. m.         307200 notepad.exe
-a----        1/4/2024  3:22 a. m.          48640 npmproxy.dll
-a----        8/7/2025  4:26 p. m.         173056 NPSM.dll
-a----      18/5/2025  10:58 a. m.         132096 NPSMDesktopProvider.dll
-a----       28/2/2025  8:24 a. m.           8192 nrtapi.dll
-a----      13/8/2025  10:55 a. m.          83208 nshdnsclient.dll
-a----      13/8/2025  10:55 a. m.          86816 nshhttp.dll
-a----        1/4/2024  3:22 a. m.         335360 nshipsec.dll
-a----      13/8/2025  10:55 a. m.         673792 nshwfp.dll
-a----      13/8/2025  10:55 a. m.          21752 nsi.dll
-a----      13/8/2025  10:55 a. m.          79360 nslookup.exe
-a----       28/2/2025  8:24 a. m.         164272 ntasn1.dll
-a----      13/8/2025  10:55 a. m.        1812520 ntdll.dll
-a----        1/4/2024  3:22 a. m.          99328 ntdsapi.dll
-a----       28/2/2025  8:24 a. m.          67584 ntlanman.dll
-a----        1/4/2024  3:22 a. m.          17920 ntlanui2.dll
-a----      13/8/2025  10:55 a. m.          59992 NtlmShared.dll
-a----      17/6/2025  10:27 a. m.         156104 ntmarta.dll
-a----      13/8/2025  10:55 a. m.         391168 ntprint.dll
-a----       28/2/2025  8:24 a. m.          62464 ntprint.exe
-a----      13/8/2025  10:55 a. m.         533504 ntshrui.dll
-a----      17/6/2025  10:27 a. m.          16896 ntvdm64.dll
-a----        1/4/2024  3:22 a. m.         571904 objsel.dll
-a----       28/2/2025  8:24 a. m.         131584 occache.dll
-a----      13/8/2025  10:55 a. m.         200704 ocsetapi.dll
-a----      18/5/2025  10:58 a. m.         659456 odbc32.dll
-a----      18/5/2025  10:58 a. m.          72704 odbcad32.exe
-a----        1/4/2024  3:22 a. m.          41472 odbcbcp.dll
-a----       28/2/2025  8:24 a. m.          24576 odbcconf.dll
-a----        1/4/2024  3:22 a. m.          22016 odbcconf.exe
-a----        1/4/2024  3:22 a. m.           4453 odbcconf.rsp
-a----        1/4/2024  3:22 a. m.         111104 odbccp32.dll
-a----        1/4/2024  3:22 a. m.          72192 odbccr32.dll
-a----        1/4/2024  3:22 a. m.          73216 odbccu32.dll
-a----       28/2/2025  8:24 a. m.         225280 odbcint.dll
-a----        1/4/2024  3:22 a. m.          10752 odbcji32.dll
-a----        1/4/2024  3:22 a. m.         325120 odbcjt32.dll
-a----        1/4/2024  3:22 a. m.         129024 odbctrac.dll
-a----        1/4/2024  3:22 a. m.           9216 oddbse32.dll
-a----        1/4/2024  3:22 a. m.           9216 odexl32.dll
-a----        1/4/2024  3:22 a. m.           9216 odfox32.dll
-a----        1/4/2024  3:22 a. m.           9216 odpdx32.dll
-a----        1/4/2024  3:22 a. m.           9216 odtext32.dll
-a----      17/6/2025  10:26 a. m.          99248 oemlicense.dll
-a----      13/8/2025  10:55 a. m.         312224 offfilt.dll
-a----      17/6/2025  10:26 a. m.          94128 offlinelsa.dll
-a----       28/2/2025  8:24 a. m.         251296 offlinesam.dll
-a----       14/3/2025  7:58 p. m.          67072 offreg.dll
-a----        1/4/2024  3:22 a. m.          38400 oflc-nz.rs
-a----        1/4/2024  3:22 a. m.           8960 ole2.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2disp.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2nls.dll
-a----      13/8/2025  10:55 a. m.        1417808 ole32.dll
-a----      13/8/2025  10:55 a. m.         379904 oleacc.dll
-a----       14/3/2025  7:58 p. m.          10752 oleacchooks.dll
-a----      17/6/2025  10:26 a. m.           4608 oleaccrc.dll
-a----      13/8/2025  10:55 a. m.         665320 oleaut32.dll
-a----      17/6/2025  10:26 a. m.         117760 olecli32.dll
-a----       28/2/2025  8:24 a. m.         169984 oledlg.dll
-a----      18/5/2025  10:58 a. m.         137728 oleprn.dll
-a----      13/8/2025  10:55 a. m.         152576 olepro32.dll
-a----      18/5/2025  10:57 a. m.          66560 olesvr32.dll
-a----       28/2/2025  8:24 a. m.          89600 olethk32.dll
-a----      18/5/2025  10:57 a. m.         187040 omadmapi.dll
-a----        1/4/2024  3:22 a. m.          33792 OnDemandBrokerClient.dll
-a----       28/2/2025  8:24 a. m.          60928 OnDemandConnRouteHelper.dll
-a----      13/8/2025  10:55 a. m.         306864 OneCoreCommonProxyStub.dll
-a----      13/8/2025  10:55 a. m.        2668792 OneCoreUAPCommonProxyStub.dll
-a----      18/5/2025  10:58 a. m.         143360 OneSettingsClient.dll
-a----      13/8/2025  10:55 a. m.         208896 onex.dll
-a----        1/4/2024  3:22 a. m.          99840 onexui.dll
-a----       28/2/2025  8:24 a. m.        8300816 onnxruntime.dll
-a----      18/5/2025  10:57 a. m.        1543680 OpcServices.dll
-a----        1/4/2024  3:24 a. m.          66560 opencl.dll
-a----      17/6/2025  10:26 a. m.          62464 openfiles.exe
-a----      13/8/2025  10:55 a. m.         835072 opengl32.dll
-a----      18/5/2025  10:58 a. m.         131760 OpenWith.exe
-a----        1/4/2024  3:22 a. m.          44032 OposHost.exe
-a----        1/4/2024  3:22 a. m.         732000 ortcengine.dll
-a----        1/4/2024  3:22 a. m.          22016 osbaseln.dll
-a----        1/4/2024  3:22 a. m.           8192 osuninst.dll
-a----      13/8/2025  10:55 a. m.         103296 p9np.dll
-a----        1/4/2024  3:22 a. m.          36352 PackagedCWALauncher.exe
-a----        1/4/2024  3:22 a. m.          85504 packager.dll
-a----        1/4/2024  3:22 a. m.          12800 panmap.dll
-a----      18/5/2025  10:58 a. m.          59424 PasswordOnWakeSettingFlyout.exe
-a----      13/8/2025  10:55 a. m.          20480 PATHPING.EXE
-a----        1/4/2024  3:22 a. m.          54784 pautoenr.dll
-a----        1/4/2024  3:22 a. m.         709632 PayloadRestrictions.dll
-a----        1/4/2024  3:22 a. m.          13824 PaymentMediatorServiceProxy.dll
-a----      13/8/2025  10:55 a. m.          61952 pcacli.dll
-a----      13/8/2025  10:55 a. m.         311808 pcaui.dll
-a----      13/8/2025  10:55 a. m.         224768 pcaui.exe
-a----        1/4/2024  3:22 a. m.          13824 pcbp.rs
-a----        1/4/2024  3:22 a. m.            150 pcl.sep
-a----      13/8/2025  10:55 a. m.         922504 PCPKsp.dll
-a----      13/8/2025  10:55 a. m.         249344 pcrpf.dll
-a----      13/8/2025  10:55 a. m.          47104 PCShellCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.          23624 pcwum.dll
-a----       14/3/2025  7:58 p. m.         235008 pdh.dll
-a----      17/6/2025  10:26 a. m.         104448 pdhui.dll
-a----       28/2/2025  8:24 a. m.         194560 PeerDist.dll
-a----        8/7/2025  4:26 p. m.         440320 PeerDistSh.dll
-a----        1/4/2024  3:22 a. m.          19456 pegi-pt.rs
-a----        1/4/2024  3:22 a. m.          19456 pegi.rs
-a----       14/3/2025  7:58 p. m.          75776 PeopleAPIs.dll
-a----        1/4/2024  3:22 a. m.          12288 PerceptionSimulation.ProxyStubs.dll
-a----       8/10/2022  7:40 a. m.          75696 perf-MSSQL16.MSSQLSERVER-sqlagtctr.dll
-a----       8/10/2022  7:40 a. m.         128944 perf-MSSQLSERVER-sqlctr16.0.1000.6.dll
-a----        1/4/2024  3:22 a. m.          40960 perfdisk.dll
-a----      17/6/2025  10:26 a. m.          22016 perfhost.exe
-a----       28/2/2025  8:24 a. m.         150016 perfmon.exe
-a----        1/4/2024  3:22 a. m.         145519 perfmon.msc
-a----        1/4/2024  3:22 a. m.          46080 perfnet.dll
-a----        1/4/2024  3:22 a. m.          39424 perfos.dll
-a----        1/4/2024  3:22 a. m.          40448 perfproc.dll
-a----       28/2/2025  8:24 a. m.          52736 perfts.dll
-a----       12/3/2025  3:26 a. m.         271872 perf_gputiming.dll
-a----      17/6/2025  10:27 a. m.          46584 pfclient.dll
-a----        1/4/2024  3:22 a. m.         169472 PhoneCallHistoryApis.dll
-a----      13/8/2025  10:55 a. m.         492032 PhoneOm.dll
-a----       14/3/2025  7:58 p. m.          63488 PhonePlatformAbstraction.dll
-a----        8/7/2025  4:26 p. m.         312832 Phoneutil.dll
-a----        1/4/2024  3:22 a. m.           2560 PhoneutilRes.dll
-a----      17/6/2025  10:26 a. m.         523776 PhotoMetadataHandler.dll
-a----      18/5/2025  10:58 a. m.         518656 PhotoScreensaver.scr
-a----       14/3/2025  7:58 p. m.         288768 photowiz.dll
-a----      18/5/2025  10:58 a. m.         111664 PickerHost.exe
-a----      18/5/2025  10:57 a. m.         285184 PickerPlatform.dll
-a----       28/2/2025  8:24 a. m.          40448 pid.dll
-a----      17/6/2025  10:27 a. m.         884152 pidgenx.dll
-a----        1/4/2024  3:22 a. m.          35840 pifmgr.dll
-a----        1/4/2024  3:22 a. m.          52224 PimIndexMaintenanceClient.dll
-a----       28/2/2025  8:24 a. m.         801792 Pimstore.dll
-a----        1/4/2024  3:22 a. m.          19456 PING.EXE
-a----      13/8/2025  10:55 a. m.         249344 PkgMgr.exe
-a----      18/5/2025  10:58 a. m.         249344 pku2u.dll
-a----        8/7/2025  4:26 p. m.        1612800 pla.dll
-a----        1/4/2024  3:22 a. m.          68608 playlistfolder.dll
-a----      18/5/2025  10:58 a. m.         113664 PlaySndSrv.dll
-a----       28/2/2025  8:24 a. m.         265216 PlayToDevice.dll
-a----      18/5/2025  10:58 a. m.         356352 PlayToManager.dll
-a----        1/4/2024  3:22 a. m.         141312 playtomenu.dll
-a----       28/2/2025  8:24 a. m.         235008 PlayToReceiver.dll
-a----        1/4/2024  3:22 a. m.          34304 PlayToStatusProvider.dll
-a----       28/2/2025  8:24 a. m.          60928 pngfilt.dll
-a----      13/8/2025  10:55 a. m.         648728 policymanager.dll
-a----        1/4/2024  3:22 a. m.         281600 polstore.dll
-a----       28/2/2025  8:23 a. m.          76288 popkeycli.dll
-a----       1/8/2025  11:34 p. m.         508928 poqexec.exe
-a----       1/4/2024  12:30 p. m.         516608 PortableDeviceApi.dll
-a----       1/4/2024  12:30 p. m.         113664 PortableDeviceClassExtension.dll
-a----       1/4/2024  12:30 p. m.          60928 PortableDeviceConnectApi.dll
-a----       1/4/2024  12:30 p. m.          64000 PortableDeviceStatus.dll
-a----        1/4/2024  3:22 a. m.         135168 PortableDeviceSyncProvider.dll
-a----       1/4/2024  12:30 p. m.         148992 PortableDeviceTypes.dll
-a----      13/8/2025  10:55 a. m.         184832 PortableDeviceWiaCompat.dll
-a----       28/2/2025  8:24 a. m.          55296 POSyncServices.dll
-a----        1/4/2024  3:22 a. m.          36864 pots.dll
-a----      18/5/2025  10:58 a. m.         236544 powercfg.cpl
-a----      13/8/2025  10:55 a. m.         168448 powercfg.exe
-a----      18/5/2025  10:58 a. m.         144384 powercpl.dll
-a----      18/5/2025  10:58 a. m.         342544 powrprof.dll
-a----      18/5/2025  10:58 a. m.         243712 PresentationHost.exe
-a----        1/4/2024  3:22 a. m.          61440 PresentationHostProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 prevhost.exe
-a----      17/6/2025  10:26 a. m.          14336 prflbmsg.dll
-a----        1/4/2024  3:22 a. m.          15360 print.exe
-a----      13/8/2025  10:55 a. m.         451072 Print.PrintSupport.Source.dll
-a----      13/8/2025  10:55 a. m.          79872 Print.Workflow.Source.dll
-a----      13/8/2025  10:54 a. m.        3389952 PrintConfig.dll
-a----        1/4/2024  3:22 a. m.          59904 PrintPlatformConfig.dll
-a----      18/5/2025  10:58 a. m.         539136 PrintRenderAPIHost.DLL
-a----      13/8/2025  10:55 a. m.         654336 printui.dll
-a----        1/4/2024  3:22 a. m.          62464 printui.exe
-a----      13/8/2025  10:55 a. m.         496640 PrintWorkflowService.dll
-a----      18/5/2025  10:58 a. m.         111104 PrintWSDAHost.dll
-a----        1/4/2024  3:22 a. m.         130560 prncache.dll
-a----      13/8/2025  10:55 a. m.         223744 prnfldr.dll
-a----      13/8/2025  10:55 a. m.         329728 prnntfy.dll
-a----      13/8/2025  10:55 a. m.         196608 prntvpt.dll
-a----      13/8/2025  10:55 a. m.         110072 profapi.dll
-a----        8/7/2025  4:26 p. m.         150368 profext.dll
-a----      13/8/2025  10:55 a. m.         889456 propsys.dll
-a----        1/4/2024  3:22 a. m.          45056 proquota.exe
-a----       28/2/2025  8:24 a. m.         546816 provcore.dll
-a----       14/3/2025  7:58 p. m.          61440 provisioningcommandscsp.dll
-a----       14/3/2025  7:58 p. m.          50176 provlaunch.exe
-a----       14/3/2025  7:58 p. m.          86528 provmigrate.dll
-a----      18/5/2025  10:58 a. m.         285696 provplatformdesktop.dll
-a----       28/2/2025  8:23 a. m.         241664 provthrd.dll
-a----        1/4/2024  3:22 a. m.         118272 ProximityCommon.dll
-a----        1/4/2024  3:22 a. m.          14848 ProximityCommonPal.dll
-a----        1/4/2024  3:22 a. m.          23552 ProximityRtapiPal.dll
-a----       14/3/2025  7:58 p. m.          69120 prvdmofcomp.dll
-a----        8/7/2025  4:26 p. m.          14848 prxyqry.dll
-a----        1/4/2024  3:22 a. m.          18040 psapi.dll
-a----        1/4/2024  3:22 a. m.             51 pscript.sep
-a----        1/4/2024  3:22 a. m.          71584 PSHED.DLL
-a----      18/5/2025  10:58 a. m.         502784 psisdecd.dll
-a----      17/6/2025  10:27 a. m.          92088 psisrndr.ax
-a----        1/4/2024  3:22 a. m.          43008 PSModuleDiscoveryProvider.dll
-a----      13/8/2025  10:55 a. m.         332288 psr.exe
-a----        1/4/2024  3:22 a. m.          14336 pstorec.dll
-a----      13/8/2025  10:55 a. m.         227840 puiapi.dll
-a----        1/4/2024  3:22 a. m.         363520 puiobj.dll
-a----       28/2/2025  8:24 a. m.          61440 pwrshplugin.dll
-a----        1/4/2024  3:22 a. m.          24576 pwrshsip.dll
-a----        1/4/2024  3:22 a. m.         134656 qasf.dll
-a----        1/4/2024  3:22 a. m.         222720 qcap.dll
-a----       28/2/2025  8:24 a. m.         303104 qdv.dll
-a----      18/5/2025  10:57 a. m.         572928 qdvd.dll
-a----        1/4/2024  3:22 a. m.         580096 qedit.dll
-a----        1/4/2024  3:22 a. m.           2560 qedwipes.dll
-a----      18/5/2025  10:57 a. m.        1506304 quartz.dll
-a----      18/5/2025  10:57 a. m.         151480 Query.dll
-a----      18/5/2025  10:58 a. m.         273408 qwave.dll
-a----        1/4/2024  3:22 a. m.          32768 RacEngn.dll
-a----       28/2/2025  8:24 a. m.         134144 racpldlg.dll
-a----        1/4/2024  3:22 a. m.          92672 radardt.dll
-a----       28/2/2025  8:24 a. m.          65024 radarrs.dll
-a----      17/6/2025  10:27 a. m.         295936 RADCUI.dll
-a----        1/4/2024  3:22 a. m.          13312 rasadhlp.dll
-a----      13/8/2025  10:55 a. m.         987648 rasapi32.dll
-a----      18/5/2025  10:58 a. m.          16384 rasautou.exe
-a----        8/7/2025  4:26 p. m.         178176 raschap.dll
-a----        8/7/2025  4:26 p. m.          87040 raschapext.dll
-a----        1/4/2024  3:22 a. m.           1820 rasctrnm.h
-a----        1/4/2024  3:22 a. m.          19968 rasctrs.dll
-a----        1/4/2024  3:22 a. m.          70656 rasdiag.dll
-a----        8/7/2025  4:26 p. m.          19968 rasdial.exe
-a----        8/7/2025  4:26 p. m.         357888 rasdlg.dll
-a----       28/2/2025  8:24 a. m.         116224 raserver.exe
-a----        8/7/2025  4:26 p. m.         287232 rasgcw.dll
-a----      13/8/2025  10:55 a. m.         172544 rasman.dll
-a----      13/8/2025  10:55 a. m.         308224 rasmontr.dll
-a----      13/8/2025  10:55 a. m.          35840 rasphone.exe
-a----        8/7/2025  4:26 p. m.          57344 rasplap.dll
-a----        8/7/2025  4:26 p. m.         297984 rasppp.dll
-a----        8/7/2025  4:26 p. m.         260096 rastapi.dll
-a----      13/8/2025  10:55 a. m.         585728 rastls.dll
-a----      13/8/2025  10:55 a. m.         284672 rastlsext.dll
-a----      13/8/2025  10:55 a. m.        1688464 rdpbase.dll
-a----        8/7/2025  4:26 p. m.         302752 rdpendp.dll
-a----       28/2/2025  8:24 a. m.          49152 RdpSa.exe
-a----        1/4/2024  3:22 a. m.          34816 RdpSaProxy.exe
-a----        1/4/2024  3:22 a. m.           9728 RdpSaPs.dll
-a----        1/4/2024  3:22 a. m.          28672 RdpSaUacHelper.exe
-a----      13/8/2025  10:55 a. m.        2069888 rdpserverbase.dll
-a----      13/8/2025  10:55 a. m.        1417728 rdpsharercom.dll
-a----        1/4/2024  3:22 a. m.         237568 rdpviewerax.dll
-a----        1/4/2024  3:22 a. m.          43008 rdrleakdiag.exe
-a----       28/2/2025  8:24 a. m.          74240 rdvvmtransport.dll
-a----      13/8/2025  10:55 a. m.         650640 ReAgent.dll
-a----      13/8/2025  10:55 a. m.          88064 ReAgentc.exe
-a----        1/4/2024  3:22 a. m.          12800 recover.exe
-a----        8/7/2025  4:26 p. m.          64512 reg.exe
-a----        1/4/2024  3:22 a. m.         207360 regapi.dll
-a----       28/2/2025  8:24 a. m.          43520 RegCtrl.dll
-a----      13/8/2025  10:55 a. m.         538112 regedit.exe
-a----       28/2/2025  8:24 a. m.          10752 regedt32.exe
-a----       28/2/2025  8:24 a. m.          41984 regini.exe
-a----        1/4/2024  3:22 a. m.          24576 Register-CimProvider.exe
-a----      13/8/2025  10:55 a. m.          76288 regsvr32.exe
-a----        8/7/2025  4:26 p. m.          34640 reguwpapi.dll
-a----      13/8/2025  10:55 a. m.          62976 ReInfo.dll
-a----        1/4/2024  3:22 a. m.         123904 rekeywiz.exe
-a----        1/4/2024  3:22 a. m.          48128 relog.exe
-a----      18/5/2025  10:57 a. m.          76560 remoteaudioendpoint.dll
-a----       28/2/2025  8:24 a. m.          95744 remotepg.dll
-a----      13/8/2025  10:55 a. m.          89600 remotesp.tsp
-a----        1/4/2024  3:22 a. m.          61952 RemoveDeviceContextHandler.dll
-a----        1/4/2024  3:22 a. m.          10240 RemoveDeviceElevated.dll
-a----        1/4/2024  3:22 a. m.           6656 rendezvousSession.tlb
-a----        1/4/2024  3:22 a. m.          19456 replace.exe
-a----       1/4/2024  12:30 p. m.         631104 RESAMPLEDMO.DLL
-a----       28/2/2025  8:24 a. m.         111616 resmon.exe
-a----        1/4/2024  3:22 a. m.          57920 ResourcePolicyClient.dll
-a----        1/4/2024  3:22 a. m.            714 RestartManager.mof
-a----        1/4/2024  3:22 a. m.            176 RestartManagerUninstall.mof
-a----      13/8/2025  10:55 a. m.         353792 resutils.dll
-a----       28/2/2025  8:24 a. m.         159744 rgb9rast.dll
-a----        1/4/2024  3:22 a. m.         498688 riched20.dll
-a----        1/4/2024  3:22 a. m.           8704 riched32.dll
-a----      17/6/2025  10:27 a. m.         530432 RMActivate.exe
-a----      17/6/2025  10:27 a. m.         548352 RMActivate_isv.exe
-a----      17/6/2025  10:27 a. m.         470016 RMActivate_ssp.exe
-a----      17/6/2025  10:27 a. m.         471040 RMActivate_ssp_isv.exe
-a----        8/7/2025  4:26 p. m.         151928 rmclient.dll
-a----      18/5/2025  10:58 a. m.          15872 RmClient.exe
-a----        1/4/2024  3:22 a. m.          11768 rnr20.dll
-a----      13/8/2025  10:55 a. m.         184832 Robocopy.exe
-a----       14/3/2025  7:58 p. m.         184440 rometadata.dll
-a----       28/2/2025  8:24 a. m.          19968 ROUTE.EXE
-a----        1/4/2024  3:22 a. m.         157696 rpchttp.dll
-a----        1/4/2024  3:22 a. m.           9216 RpcNs4.dll
-a----      13/8/2025  10:55 a. m.          84992 rpcnsh.dll
-a----       28/2/2025  8:24 a. m.          27136 RpcPing.exe
-a----      13/8/2025  10:55 a. m.         772208 rpcrt4.dll
-a----      13/8/2025  10:55 a. m.          57408 RpcRtRemote.dll
-a----       1/4/2024  12:30 p. m.          41984 rrinstaller.exe
-a----      13/8/2025  10:55 a. m.         203024 rsaenh.dll
-a----        1/4/2024  3:22 a. m.         130048 rshx32.dll
-a----       1/4/2024  12:30 p. m.          43566 rsop.msc
-a----        8/7/2025  4:26 p. m.         201728 RstrtMgr.dll
-a----      13/8/2025  10:55 a. m.         131584 rtffilt.dll
-a----       14/5/2025  6:39 p. m.         268248 RTHDASIO.dll
-a----        8/7/2025  4:26 p. m.         164352 rtm.dll
-a----        1/4/2024  3:22 a. m.         915296 rtmcodecs.dll
-a----      18/5/2025  10:58 a. m.         364544 RTMediaFrame.dll
-a----        1/4/2024  3:22 a. m.          55376 rtmmvrortc.dll
-a----        1/4/2024  3:22 a. m.         980320 rtmpal.dll
-a----        1/4/2024  3:22 a. m.        3860832 rtmpltfm.dll
-a----       28/2/2025  8:24 a. m.          58880 rtutils.dll
-a----      13/8/2025  10:55 a. m.         212312 RTWorkQ.dll
-a----        1/4/2024  3:22 a. m.          18944 runas.exe
-a----      17/6/2025  10:26 a. m.          42496 rundll32.exe
-a----        1/4/2024  3:22 a. m.          25088 RunLegacyCPLElevated.exe
-a----      13/8/2025  10:55 a. m.          96256 runonce.exe
-a----      13/8/2025  10:55 a. m.          74752 samcli.dll
-a----      13/8/2025  10:55 a. m.         105984 samlib.dll
-a----       14/3/2025  7:58 p. m.          10240 sas.dll
-a----      13/8/2025  10:55 a. m.         761344 sbe.dll
-a----       28/2/2025  8:24 a. m.         160768 sbeio.dll
-a----        1/4/2024  3:22 a. m.          66048 sberes.dll
-a----        8/7/2025  4:26 p. m.          66048 sc.exe
-a----        1/4/2024  3:22 a. m.         249856 scansetting.dll
-a----       14/3/2025  7:58 p. m.          69120 SCardDlg.dll
-a----      18/5/2025  10:58 a. m.         259072 scecli.dll
-a----      13/8/2025  10:55 a. m.         452096 scesrv.dll
-a----      13/8/2025  10:55 a. m.         557056 schannel.dll
-a----        1/4/2024  3:22 a. m.          18432 schedcli.dll
-a----      17/6/2025  10:26 a. m.         230912 schtasks.exe
-a----       28/2/2025  8:24 a. m.         256512 scksp.dll
-a----        1/4/2024  3:22 a. m.          73216 scripto.dll
-a----        1/4/2024  3:22 a. m.          34304 scrnsave.scr
-a----      13/8/2025  10:55 a. m.         197120 scrobj.dll
-a----       1/4/2024  12:30 p. m.         471552 scrptadm.dll
-a----      13/8/2025  10:55 a. m.         175616 scrrun.dll
-a----      13/8/2025  10:55 a. m.         226304 sdbinst.exe
-a----       28/2/2025  8:24 a. m.          64512 sdchange.exe
-a----        8/7/2025  4:26 p. m.         243712 sdiageng.dll
-a----        1/4/2024  3:22 a. m.          43520 sdiagnhost.exe
-a----        1/4/2024  3:22 a. m.         151552 sdiagprv.dll
-a----       14/3/2025  7:58 p. m.         444928 sdohlp.dll
-a----      13/8/2025  10:55 a. m.         331264 Search.ProtocolHandler.MAPI2.dll
-a----      13/8/2025  10:55 a. m.         408064 SearchFilterHost.exe
-a----      13/8/2025  10:55 a. m.         480768 SearchFolder.dll
-a----      13/8/2025  10:55 a. m.         815616 SearchIndexer.exe
-a----      13/8/2025  10:55 a. m.         680960 SearchIndexerCore.dll
-a----      13/8/2025  10:55 a. m.         545792 SearchProtocolHost.exe
-a----       28/2/2025  8:24 a. m.          38912 SecEdit.exe
-a----      13/8/2025  10:55 a. m.         529504 sechost.dll
-a----      17/6/2025  10:27 a. m.         342016 secproc.dll
-a----        8/7/2025  4:26 p. m.         339968 secproc_isv.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp_isv.dll
-a----        1/4/2024  3:22 a. m.          20992 secur32.dll
-a----        1/4/2024  3:22 a. m.           5120 security.dll
-a----        1/4/2024  3:22 a. m.           5783 SecurityAndMaintenance.png
-a----        1/4/2024  3:22 a. m.           2613 SecurityAndMaintenance_Alert.png
-a----        1/4/2024  3:22 a. m.           6873 SecurityAndMaintenance_Error.png
-a----       28/2/2025  8:24 a. m.          26312 SecurityCenterBrokerPS.dll
-a----       14/3/2025  7:58 p. m.          19968 SEMgrPS.dll
-a----      13/8/2025  10:55 a. m.         185856 sendmail.dll
-a----        1/4/2024  3:22 a. m.          11776 SensApi.dll
-a----        8/7/2025  4:26 p. m.         321024 SensorsApi.dll
-a----        1/4/2024  3:22 a. m.           2560 SensorsCpl.dll
-a----       14/3/2025  7:58 p. m.          92080 SensorsNativeApi.dll
-a----      13/8/2025  10:55 a. m.         270704 SensorsNativeApi.V2.dll
-a----      13/8/2025  10:55 a. m.         184472 SensorsUtilsV2.dll
-a----        1/4/2024  3:22 a. m.          16384 serialui.dll
-a----        1/4/2024  3:22 a. m.          92746 services.msc
-a----      13/8/2025  10:55 a. m.         749504 ServicingCommon.dll
-a----       28/2/2025  8:24 a. m.          19456 serwvdrv.dll
-a----      13/8/2025  10:55 a. m.         511488 SessEnv.dll
-a----        6/8/2023  8:58 p. m.         528160 SET2D35.tmp
-a----      18/5/2025  10:58 a. m.         113664 sethc.exe
-a----      17/6/2025  10:27 a. m.          34304 SettingSyncDownloadHelper.dll
-a----      17/6/2025  10:27 a. m.          26624 setup16.exe
-a----      13/8/2025  10:55 a. m.        4551960 setupapi.dll
-a----        8/7/2025  4:26 p. m.         144808 setupcl.dll
-a----      13/8/2025  10:55 a. m.         130048 setupcln.dll
-a----      13/8/2025  10:55 a. m.         228864 setupugc.exe
-a----        1/4/2024  3:22 a. m.          48128 setx.exe
-a----        1/4/2024  3:22 a. m.          12280 sfc.dll
-a----      13/8/2025  10:55 a. m.          70144 sfc.exe
-a----        1/4/2024  3:22 a. m.          21176 sfc_os.dll
-a----        8/7/2025  4:26 p. m.         117248 shacct.dll
-a----        8/7/2025  4:26 p. m.          64512 shacctprofile.dll
-a----      13/8/2025  10:55 a. m.         596992 ShareHost.dll
-a----      13/8/2025  10:55 a. m.         837288 SHCore.dll
-a----      13/8/2025  10:55 a. m.         512000 shdocvw.dll
-a----      13/8/2025  10:55 a. m.        6484176 shell32.dll
-a----      13/8/2025  10:55 a. m.         507392 ShellCommonCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.         108032 shellstyle.dll
-a----        1/4/2024  3:22 a. m.           9216 shfolder.dll
-a----        1/4/2024  3:22 a. m.          24064 shgina.dll
-a----        1/4/2024  3:22 a. m.          16740 ShiftJIS.uce
-a----       28/2/2025  8:24 a. m.           6144 shimeng.dll
-a----       28/2/2025  8:24 a. m.          30208 shimgvw.dll
-a----      13/8/2025  10:55 a. m.         342456 shlwapi.dll
-a----        1/4/2024  3:22 a. m.          18944 shpafact.dll
-a----      17/6/2025  10:27 a. m.          47616 shrpubw.exe
-a----        1/4/2024  3:22 a. m.         115712 shsetup.dll
-a----      13/8/2025  10:55 a. m.         227328 shsvcs.dll
-a----        1/4/2024  3:22 a. m.          22016 shunimpl.dll
-a----        1/4/2024  3:22 a. m.          24064 shutdown.exe
-a----        1/4/2024  3:22 a. m.          25600 shutdownext.dll
-a----      17/6/2025  10:27 a. m.         450048 shwebsvc.dll
-a----       28/2/2025  8:24 a. m.          43008 signdrv.dll
-a----        8/7/2025  4:26 p. m.         145920 SimAuth.dll
-a----        8/7/2025  4:26 p. m.          99840 SimCfg.dll
-a----        1/4/2024  3:22 a. m.           8192 simpdata.tlb
-a----       28/2/2025  8:24 a. m.         169376 slc.dll
-a----        8/7/2025  4:26 p. m.          21504 slcext.dll
-a----        1/4/2024  3:22 a. m.         145712 slmgr.vbs
-a----        1/4/2024  3:22 a. m.          81920 slwga.dll
-a----      13/8/2025  10:55 a. m.         671232 SmartcardCredentialProvider.dll
-a----        8/7/2025  4:26 p. m.        4009376 smartscreen.dll
-a----        8/7/2025  4:26 p. m.          63488 smartscreenps.dll
-a----        1/4/2024  3:22 a. m.          89088 SMBHelperClass.dll
-a----      13/8/2025  10:55 a. m.          53144 smphost.dll
-a----       28/2/2025  8:24 a. m.         245424 SndVol.exe
-a----        8/7/2025  4:26 p. m.         222720 SndVolSSO.dll
-a----       28/2/2025  8:24 a. m.          26112 snmpapi.dll
-a----        1/4/2024  3:22 a. m.          93184 socialapis.dll
-a----      13/8/2025  10:55 a. m.         192512 softkbd.dll
-a----        1/4/2024  3:22 a. m.          10752 softpub.dll
-a----        1/4/2024  3:22 a. m.          24064 sort.exe
-a----        1/4/2024  3:22 a. m.          41472 SortServer2003Compat.dll
-a----        1/4/2024  3:22 a. m.          44544 SortWindows61.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows62.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows63.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows64.dll
-a----        1/4/2024  3:22 a. m.          56320 SortWindows6Compat.dll
-a----      18/5/2025  10:57 a. m.         142848 SpatialAudioLicenseSrv.exe
-a----      17/6/2025  10:27 a. m.          95744 spbcd.dll
-a----       28/2/2025  8:24 a. m.          92672 spfileq.dll
-a----        1/4/2024  3:22 a. m.          84480 spinf.dll
-a----        1/4/2024  3:22 a. m.           9728 spnet.dll
-a----        8/7/2025  4:26 p. m.          77312 spopk.dll
-a----       28/2/2025  8:24 a. m.         220160 spp.dll
-a----      13/8/2025  10:55 a. m.         112640 sppc.dll
-a----        8/7/2025  4:26 p. m.         614400 sppcext.dll
-a----      17/6/2025  10:27 a. m.         328704 sppcomapi.dll
-a----        8/7/2025  4:26 p. m.         132096 sppwmi.dll
-a----        1/4/2024  3:22 a. m.          12800 spwinsat.dll
-a----      18/5/2025  10:58 a. m.         430000 spwizeng.dll
-a----       28/2/2025  8:24 a. m.          11776 spwmp.dll
-a----       8/10/2022  6:33 a. m.          26289 SQLServerManager16.msc
-a----      18/5/2025  10:58 a. m.         691712 sqlsrv32.dll
-a----        1/4/2024  3:22 a. m.          94208 sqlsrv32.rll
-a----        1/4/2024  3:22 a. m.         188768 sqlunirl.dll
-a----        1/4/2024  3:22 a. m.          17760 sqlwid.dll
-a----        1/4/2024  3:22 a. m.          43872 sqlwoa.dll
-a----       28/2/2025  8:24 a. m.          44888 sqmapi.dll
-a----      13/8/2025  10:54 a. m.         254976 srchadmin.dll
-a----      17/6/2025  10:27 a. m.          61952 srclient.dll
-a----        1/4/2024  3:22 a. m.          16384 srdelayed.exe
-a----       1/4/2024  12:30 p. m.         279040 srm.dll
-a----       1/4/2024  12:30 p. m.         936448 srmclient.dll
-a----       1/4/2024  12:30 p. m.          90112 srmlib.dll
-a----        1/4/2024  3:22 a. m.          11292 srms-apr-v.dat
-a----        1/4/2024  3:22 a. m.          19485 srms-apr.dat
-a----       28/2/2025  8:24 a. m.         480768 srmscan.dll
-a----       1/4/2024  12:30 p. m.         131584 srmshell.dll
-a----       14/3/2025  7:57 p. m.         201728 srmstormod.dll
-a----       1/4/2024  12:30 p. m.          69632 srmtrace.dll
-a----       1/4/2024  12:30 p. m.          15360 srm_ps.dll
-a----      17/6/2025  10:26 a. m.         156672 srpapi.dll
-a----       1/4/2024  12:30 p. m.          33280 SrpUxNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          50176 srumapi.dll
-a----      13/8/2025  10:55 a. m.         274432 srumsvc.dll
-a----        1/4/2024  3:22 a. m.          82112 srvcli.dll
-a----       28/2/2025  8:24 a. m.          39424 sscore.dll
-a----      17/6/2025  10:26 a. m.         101888 ssdm.dll
-a----      13/8/2025  10:55 a. m.          49152 ssdpapi.dll
-a----        8/7/2025  4:26 p. m.         166896 sspicli.dll
-a----      17/6/2025  10:26 a. m.         119224 SSShim.dll
-a----        1/4/2024  3:22 a. m.          67072 sstpcfg.dll
-a----        1/4/2024  3:22 a. m.          22016 Startupscan.dll
-a----      13/8/2025  10:55 a. m.         679744 StateRepository.Core.dll
-a----        1/4/2024  3:22 a. m.          54784 stclient.dll
-a----        1/4/2024  3:22 a. m.          18432 stdole2.tlb
-a----        1/4/2024  3:22 a. m.           7168 stdole32.tlb
-a----      18/5/2025  10:58 a. m.         252928 sti.dll
-a----      13/8/2025  10:55 a. m.         340480 stobject.dll
-a----        1/4/2024  3:22 a. m.           8960 storage.dll
-a----        1/4/2024  3:22 a. m.          88576 StorageContextHandler.dll
-a----      13/8/2025  10:55 a. m.        2103296 storagewmi.dll
-a----        1/4/2024  3:22 a. m.          22016 storagewmi_passthru.dll
-a----      17/6/2025  10:27 a. m.         143360 stordiag.exe
-a----       28/2/2025  8:24 a. m.          58368 Storprop.dll
-a----      13/8/2025  10:55 a. m.         620352 StructuredQuery.dll
-a----        1/4/2024  3:22 a. m.          93702 SubRange.uce
-a----        1/4/2024  3:22 a. m.          15360 subst.exe
-a----      18/5/2025  10:58 a. m.         140800 sud.dll
-a----       28/2/2025  8:24 a. m.         936368 sudo.exe
-a----      17/6/2025  10:27 a. m.          53320 svchost.exe
-a----       28/2/2025  8:24 a. m.          28672 sxproxy.dll
-a----        1/4/2024  3:22 a. m.         533136 sxs.dll
-a----       28/2/2025  8:24 a. m.          20480 sxshared.dll
-a----        1/4/2024  3:22 a. m.          28672 sxsstore.dll
-a----        1/4/2024  3:22 a. m.          33792 sxstrace.exe
-a----      18/5/2025  10:58 a. m.         407552 SyncCenter.dll
-a----      31/3/2024  12:44 p. m.         494080 SyncController.dll
-a----        1/4/2024  3:22 a. m.          40960 SyncHost.exe
-a----        1/4/2024  3:22 a. m.          13312 SyncHostps.dll
-a----        1/4/2024  3:22 a. m.         356864 SyncInfrastructure.dll
-a----        1/4/2024  3:22 a. m.          17920 SyncInfrastructureps.dll
-a----      31/3/2024  12:47 p. m.          52224 SyncProxy.dll
-a----        1/4/2024  3:22 a. m.          64000 Syncreg.dll
-a----      17/6/2025  10:26 a. m.           2560 SyncRes.dll
-a----      13/8/2025  10:55 a. m.         308224 SyncSettings.dll
-a----       28/2/2025  8:24 a. m.         312320 syncutil.dll
-a----        8/7/2025  4:26 p. m.         121344 sysdm.cpl
-a----      13/8/2025  10:55 a. m.         402432 sysmon.ocx
-a----        1/4/2024  3:22 a. m.           3317 sysprint.sep
-a----        1/4/2024  3:22 a. m.           3666 sysprtj.sep
-a----        1/4/2024  3:22 a. m.          28672 syssetup.dll
-a----      18/5/2025  10:58 a. m.          88576 systemcpl.dll
-a----        1/4/2024  3:22 a. m.          25600 SystemEventsBrokerClient.dll
-a----      17/6/2025  10:27 a. m.          84992 systeminfo.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesAdvanced.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesComputerName.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesDataExecutionPrevention.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesHardware.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesPerformance.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesProtection.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesRemote.exe
-a----      13/8/2025  10:55 a. m.         932248 SystemSettings.DataModel.dll
-a----        1/4/2024  3:22 a. m.          46592 SystemSupportInfo.dll
-a----      18/5/2025  10:57 a. m.          75264 SystemUWPLauncher.exe
-a----        1/4/2024  3:22 a. m.          10240 systray.exe
-a----        1/4/2024  3:22 a. m.         141824 t2embed.dll
-a----        1/4/2024  3:22 a. m.          53760 takeown.exe
-a----      13/8/2025  10:55 a. m.         866304 tapi3.dll
-a----      13/8/2025  10:55 a. m.         202240 tapi32.dll
-a----        1/4/2024  3:22 a. m.          62896 TapiMigPlugin.dll
-a----      17/6/2025  10:27 a. m.          10752 tapiperf.dll
-a----      13/8/2025  10:55 a. m.         276992 tapisrv.dll
-a----        1/4/2024  3:22 a. m.          10240 TapiSysprep.dll
-a----      17/6/2025  10:27 a. m.           2560 tapiui.dll
-a----        1/4/2024  3:22 a. m.          13312 TapiUnattend.exe
-a----      13/8/2025  10:54 a. m.          47104 tar.exe
-a----       28/2/2025  8:24 a. m.         294912 TaskApis.dll
-a----      17/6/2025  10:27 a. m.         355328 taskcomp.dll
-a----        1/4/2024  3:22 a. m.          76288 taskkill.exe
-a----        1/4/2024  3:22 a. m.          82432 tasklist.exe
-a----      13/8/2025  10:55 a. m.         764928 TaskManagerDataLayer.dll
-a----      13/8/2025  10:55 a. m.        4542104 Taskmgr.exe
-a----       28/2/2025  8:24 a. m.         531016 taskschd.dll
-a----        1/4/2024  3:22 a. m.         145059 taskschd.msc
-a----        1/4/2024  3:22 a. m.          33280 TaskSchdPS.dll
-a----      18/5/2025  10:58 a. m.          61440 tbauth.dll
-a----      13/8/2025  10:55 a. m.          78088 tbs.dll
-a----        1/4/2024  3:22 a. m.          14848 tcmsetup.exe
-a----      18/5/2025  10:58 a. m.           1760 tcpbidi.xml
-a----      13/8/2025  10:55 a. m.         246784 tcpipcfg.dll
-a----        1/4/2024  3:22 a. m.          32768 tcpmib.dll
-a----      13/8/2025  10:55 a. m.         114176 tcpmonui.dll
-a----       28/2/2025  8:24 a. m.          10752 TCPSVCS.EXE
-a----        1/4/2024  3:22 a. m.          75776 tdc.ocx
-a----       28/2/2025  8:23 a. m.         359424 tdh.dll
-a----      13/8/2025  10:55 a. m.         508416 tdhres.dll
-a----        1/4/2024  2:21 a. m.         261248 TEEManagement.dll
-a----      17/6/2025  10:27 a. m.         107520 telephon.cpl
-a----       28/2/2025  8:24 a. m.          82432 TempSignedLicenseExchangeTask.dll
-a----        8/7/2025  4:27 p. m.          86944 TenantRestrictionsPlugin.dll
-a----        1/4/2024  3:22 a. m.         367616 termmgr.dll
-a----      18/5/2025  10:57 a. m.          68608 tetheringclient.dll
-a----      13/8/2025  10:55 a. m.        1086776 TextInputFramework.dll
-a----      13/8/2025  10:55 a. m.         445952 TextInputMethodFormatter.dll
-a----      17/6/2025  10:26 a. m.         675664 TextShaping.dll
-a----      17/6/2025  10:27 a. m.         427520 themecpl.dll
-a----      13/8/2025  10:55 a. m.         430080 themeui.dll
-a----        1/4/2024  3:22 a. m.          58368 threadpoolwinrt.dll
-a----      18/5/2025  10:58 a. m.         332728 thumbcache.dll
-a----        1/4/2024  3:22 a. m.          51200 ThumbnailExtractionHost.exe
-a----      13/8/2025  10:55 a. m.         503296 TileDataRepository.dll
-a----      17/6/2025  10:27 a. m.         182272 timedate.cpl
-a----        1/4/2024  3:22 a. m.           9728 TimeDateMUICallback.dll
-a----        1/4/2024  3:22 a. m.          26112 timeout.exe
-a----      17/6/2025  10:27 a. m.          33792 tlscsp.dll
-a----        1/4/2024  3:22 a. m.          41984 tokenbinding.dll
-a----        8/7/2025  4:26 p. m.        1272320 TokenBroker.dll
-a----       28/2/2025  8:24 a. m.          41472 TokenBrokerCookies.exe
-a----      17/6/2025  10:27 a. m.          60416 TokenBrokerUI.dll
-a----        1/4/2024  3:22 a. m.         144862 tpm.msc
-a----      13/8/2025  10:55 a. m.           3584 TpmCertResources.dll
-a----        1/4/2024  3:22 a. m.          42496 tpmcompc.dll
-a----      13/8/2025  10:55 a. m.        1295360 TpmCoreProvisioning.dll
-a----        1/4/2024  3:22 a. m.          61952 TpmInit.exe
-a----      13/8/2025  10:55 a. m.         324096 TpmTool.exe
-a----      13/8/2025  10:55 a. m.        2916864 tquery.dll
-a----       28/2/2025  8:24 a. m.         363008 tracerpt.exe
-a----       28/2/2025  8:24 a. m.          15360 TRACERT.EXE
-a----        1/4/2024  3:22 a. m.          36352 traffic.dll
-a----        1/4/2024  3:22 a. m.          17920 tree.com
-a----        1/4/2024  3:22 a. m.          94720 TrustedSignalCredProv.dll
-a----        1/4/2024  3:22 a. m.          16384 tsbyuv.dll
-a----        8/7/2025  4:26 p. m.          56320 tsgqec.dll
-a----        1/4/2024  3:22 a. m.         368880 tsmf.dll
-a----        8/7/2025  4:26 p. m.         119296 TSpkg.dll
-a----        1/4/2024  3:22 a. m.          58368 TSTheme.exe
-a----      17/6/2025  10:27 a. m.         937472 TSWorkspace.dll
-a----      18/5/2025  10:58 a. m.         249424 ttdinject.exe
-a----      18/5/2025  10:58 a. m.          42800 ttdloader.dll
-a----      18/5/2025  10:58 a. m.          55728 ttdplm.dll
-a----      18/5/2025  10:58 a. m.         699816 ttdrecord.dll
-a----      18/5/2025  10:58 a. m.        1195656 ttdrecordcpu.dll
-a----        8/7/2025  4:26 p. m.         271360 TtlsAuth.dll
-a----        8/7/2025  4:26 p. m.         144896 TtlsCfg.dll
-a----       28/2/2025  8:23 a. m.         133632 TtlsExt.dll
-a----      18/5/2025  10:58 a. m.         113040 tttracer.exe
-a----       28/2/2025  8:24 a. m.          48128 tvratings.dll
-a----      13/8/2025  10:55 a. m.         194560 twext.dll
-a----      13/8/2025  10:55 a. m.        1943072 twinapi.appcore.dll
-a----        8/7/2025  4:26 p. m.         589824 twinapi.dll
-a----      13/8/2025  10:55 a. m.         670720 twinui.appcore.dll
-a----      13/8/2025  10:55 a. m.        4358656 twinui.dll
-a----       28/2/2025  8:24 a. m.          97280 txflog.dll
-a----        1/4/2024  3:22 a. m.          12288 txfw32.dll
-a----        1/4/2024  3:22 a. m.           8960 typelib.dll
-a----       28/2/2025  8:24 a. m.          50688 typeperf.exe
-a----        8/7/2025  4:26 p. m.         154112 tzautoupdate.dll
-a----       14/3/2025  7:58 p. m.           2560 tzres.dll
-a----        1/4/2024  3:22 a. m.          33792 tzutil.exe
-a----      13/8/2025  10:55 a. m.        1114152 ucrtbase.dll
-a----       12/3/2025  3:26 a. m.        1522232 ucrtbased.dll
-a----        1/4/2024  3:22 a. m.         729000 ucrtbase_clr0400.dll
-a----      13/8/2025  10:55 a. m.          59392 udhisapi.dll
-a----        1/4/2024  3:22 a. m.           3420 UevCustomActionTypes.tlb
-a----       28/2/2025  8:23 a. m.          96768 uexfat.dll
-a----       28/2/2025  8:23 a. m.         124416 ufat.dll
-a----      13/8/2025  10:55 a. m.         759808 UiaManager.dll
-a----        1/4/2024  3:22 a. m.         237568 UIAnimation.dll
-a----      13/8/2025  10:55 a. m.        3429376 UIAutomationCore.dll
-a----        1/4/2024  3:22 a. m.          34816 uicom.dll
-a----      17/6/2025  10:27 a. m.          10240 UIManagerBrokerps.dll
-a----      13/8/2025  10:55 a. m.         394752 uireng.dll
-a----        1/4/2024  3:22 a. m.        3474944 UIRibbon.dll
-a----        1/4/2024  3:22 a. m.         154032 ulib.dll
-a----        1/4/2024  3:22 a. m.          17408 umdmxfrm.dll
-a----       28/2/2025  8:24 a. m.          51608 umpdc.dll
-a----      18/5/2025  10:57 a. m.          84992 unenrollhook.dll
-a----       28/2/2025  8:24 a. m.         256512 unimdm.tsp
-a----        1/4/2024  3:22 a. m.          63488 unimdmat.dll
-a----       28/2/2025  8:24 a. m.          18432 uniplat.dll
-a----      18/5/2025  10:58 a. m.         931840 Unistore.dll
-a----       28/2/2025  8:24 a. m.          50688 unlodctr.exe
-a----       28/2/2025  8:24 a. m.         204800 unregmp2.exe
-a----        1/4/2024  3:22 a. m.         553472 untfs.dll
-a----      17/6/2025  10:26 a. m.         431560 UpdateCompression.dll
-a----      13/8/2025  10:55 a. m.         354816 upnp.dll
-a----      13/8/2025  10:55 a. m.          36352 upnpcont.exe
-a----      13/8/2025  10:55 a. m.         385536 upnphost.dll
-a----      13/8/2025  10:55 a. m.        1169408 uReFS.dll
-a----       28/2/2025  8:24 a. m.         453120 uReFSv1.dll
-a----        1/4/2024  3:22 a. m.          25088 ureg.dll
-a----        1/4/2024  3:22 a. m.         310784 url.dll
-a----      13/8/2025  10:55 a. m.        1706496 urlmon.dll
-a----        8/7/2025  4:26 p. m.          93696 usbceip.dll
-a----       28/2/2025  8:24 a. m.          12288 usbperf.dll
-a----        1/4/2024  3:22 a. m.          76800 usbui.dll
-a----      17/6/2025  10:27 a. m.           4608 user.exe
-a----      13/8/2025  10:55 a. m.        1850656 user32.dll
-a----        1/4/2024  3:22 a. m.          44320 UserAccountBroker.exe
-a----      13/8/2025  10:55 a. m.         127488 UserAccountControlSettings.dll
-a----      18/5/2025  10:58 a. m.         123904 UserAccountControlSettings.exe
-a----      13/8/2025  10:55 a. m.         171520 useractivitybroker.dll
-a----      13/8/2025  10:55 a. m.         607232 usercpl.dll
-a----       28/2/2025  8:24 a. m.           8192 UserDataAccessRes.dll
-a----       28/2/2025  8:24 a. m.         281600 UserDataAccountApis.dll
-a----       28/2/2025  8:24 a. m.          37376 UserDataLanguageUtil.dll
-a----       28/2/2025  8:24 a. m.          52736 UserDataPlatformHelperUtil.dll
-a----      18/5/2025  10:58 a. m.          97280 UserDataTimeUtil.dll
-a----       28/2/2025  8:24 a. m.          37888 UserDataTypeHelperUtil.dll
-a----      17/6/2025  10:27 a. m.         152576 UserDeviceRegistration.dll
-a----      17/6/2025  10:27 a. m.         262144 UserDeviceRegistration.Ngc.dll
-a----       28/2/2025  8:24 a. m.         121440 userenv.dll
-a----        8/7/2025  4:26 p. m.         110080 userinit.exe
-a----        1/4/2024  3:22 a. m.          37376 userinitext.dll
-a----      18/5/2025  10:57 a. m.          64000 UserLanguageProfileCallback.dll
-a----       28/2/2025  8:24 a. m.          63080 usermgrcli.dll
-a----      18/5/2025  10:57 a. m.         257024 UserMgrProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 usk.rs
-a----      13/8/2025  10:55 a. m.          98304 usoapi.dll
-a----        1/4/2024  3:22 a. m.          78336 usp10.dll
-a----        1/4/2024  3:22 a. m.          41472 ustprov.dll
-a----       28/2/2025  8:24 a. m.          31664 utcapi.dll
-a----        1/4/2024  3:22 a. m.          42824 utildll.dll
-a----      13/8/2025  10:55 a. m.         279040 Utilman.exe
-a----        1/4/2024  3:22 a. m.         143360 uudf.dll
-a----      13/8/2025  10:55 a. m.         116224 UXInit.dll
-a----       28/2/2025  8:24 a. m.         122296 uxlib.dll
-a----       28/2/2025  8:24 a. m.          12744 uxlibres.dll
-a----      13/8/2025  10:55 a. m.         518144 uxtheme.dll
-a----       14/3/2025  7:58 p. m.         261120 Vault.dll
-a----       28/2/2025  8:23 a. m.         218624 vaultcli.dll
-a----        1/4/2024  3:22 a. m.          30749 vbajet32.dll
-a----        1/4/2024  3:22 a. m.         162736 VBICodec.ax
-a----        1/4/2024  3:22 a. m.          51616 vbisurf.ax
-a----      13/8/2025  10:55 a. m.         569856 vbscript.dll
-a----       11/6/2025  5:25 a. m.         383616 vcamp140.dll
-a----      20/10/2024  3:58 p. m.         762424 vcamp140d.dll
-a----       28/2/2025  8:24 a. m.         147968 VCardParser.dll
-a----       26/7/2012  6:08 p. m.         251864 vccorlib110.dll
-a----       5/10/2013  1:38 a. m.         247984 vccorlib120.dll
-a----       11/6/2025  5:25 a. m.         287360 vccorlib140.dll
-a----      20/10/2024  3:58 p. m.        1278520 vccorlib140d.dll
-a----       11/6/2025  5:25 a. m.         163488 vcomp140.dll
-a----      20/10/2024  3:58 p. m.         171576 vcomp140d.dll
-a----       11/6/2025  5:25 a. m.          91216 vcruntime140.dll
-a----      20/10/2024  3:58 p. m.         116280 vcruntime140d.dll
-a----        1/4/2024  3:22 a. m.          79776 vcruntime140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          36000 vcruntime140_threads.dll
-a----        1/4/2024  3:22 a. m.          18432 vdmdbg.dll
-a----       28/2/2025  8:23 a. m.          36864 vds_ps.dll
-a----        1/4/2024  3:22 a. m.          12288 verclsid.exe
-a----       28/2/2025  8:24 a. m.         352704 verifier.dll
-a----        1/4/2024  3:22 a. m.         159232 verifiergui.exe
-a----        1/4/2024  3:22 a. m.          28976 version.dll
-a----       12/3/2025  3:19 a. m.         373624 vfbasics.dll
-a----       12/3/2025  3:19 a. m.          64168 vfcompat.dll
-a----       12/3/2025  3:19 a. m.          37872 vfcuzz.dll
-a----       12/3/2025  3:19 a. m.         237800 vfluapriv.dll
-a----       12/3/2025  3:19 a. m.          81200 vfnet.dll
-a----       12/3/2025  3:19 a. m.          36336 vfntlmless.dll
-a----       12/3/2025  3:19 a. m.          59560 vfnws.dll
-a----       12/3/2025  3:19 a. m.         316304 vfprint.dll
-a----       12/3/2025  3:19 a. m.         817848 vfprintpthelper.dll
-a----       12/3/2025  3:26 a. m.          87992 vfrdvcompat.dll
-a----       28/2/2025  8:24 a. m.          60416 vfwwdm32.dll
-a----        1/4/2024  3:22 a. m.          41792 vidcap.ax
-a----        8/7/2025  4:26 p. m.         104840 VIDRESZR.DLL
-a----       28/2/2025  8:24 a. m.          63792 virtdisk.dll
-a----      17/6/2025  10:26 a. m.          94208 VirtualSurroundApo.dll
-a----        1/4/2024  3:22 a. m.          79360 VoiceActivationManager.dll
-a----      17/6/2025  10:27 a. m.         161792 VoipRT.dll
-a----        1/4/2024  3:22 a. m.          44544 vpnikeapi.dll
-a----       12/3/2025  3:19 a. m.         170568 vrfcore.dll
-a----      18/5/2025  10:58 a. m.          11264 VscMgrPS.dll
-a----       12/3/2025  3:26 a. m.          57408 VSD3DRefDebug.dll
-a----       14/3/2025  7:58 p. m.        1191424 vssapi.dll
-a----       28/2/2025  8:24 a. m.          60416 vsstrace.dll
-a----        1/4/2024  3:22 a. m.          24576 vss_ps.dll
-a----        1/4/2024  6:56 p. m.        1305104 vulkan-1-999-0-0-0.dll
-a----       17/6/2025  4:11 p. m.        1240024 vulkan-1.dll
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo-1-999-0-0-0.exe
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo.exe
-a----      17/6/2025  10:27 a. m.         222720 w32tm.exe
-a----        1/4/2024  3:22 a. m.          29184 w32topl.dll
-a----        1/4/2024  3:22 a. m.          61440 WABSyncProvider.dll
-a----        1/4/2024  3:22 a. m.          33792 waitfor.exe
-a----        8/7/2025  4:26 p. m.          33792 WalletBackgroundServiceProxy.dll
-a----        1/4/2024  3:22 a. m.          32256 WalletProxy.dll
-a----       28/2/2025  8:24 a. m.         227840 wavemsp.dll
-a----        1/4/2024  3:22 a. m.         399360 wbemcomn.dll
-a----      18/5/2025  10:58 a. m.         133632 wcmapi.dll
-a----       28/2/2025  8:24 a. m.         117248 WcnApi.dll
-a----      13/8/2025  10:55 a. m.         302080 wcnwiz.dll
-a----        8/7/2025  4:26 p. m.         664576 wdc.dll
-a----      13/8/2025  10:55 a. m.          84480 wdi.dll
-a----      13/8/2025  10:55 a. m.         261120 wdigest.dll
-a----       28/2/2025  8:23 a. m.         223232 wdmaud.drv
-a----        1/4/2024  3:22 a. m.         213296 wdscore.dll
-a----        1/4/2024  3:22 a. m.           4608 WEB.rs
-a----      13/8/2025  10:55 a. m.        1568768 webauthn.dll
-a----      18/5/2025  10:58 a. m.         837120 WebcamUi.dll
-a----        1/4/2024  3:22 a. m.         240640 webcheck.dll
-a----        1/4/2024  3:22 a. m.         194048 WebClnt.dll
-a----      13/8/2025  10:55 a. m.         599656 webio.dll
-a----        8/7/2025  4:26 p. m.         874496 webplatstorageserver.dll
-a----      13/8/2025  10:55 a. m.        1033064 webservices.dll
-a----      18/5/2025  10:58 a. m.          38400 Websocket.dll
-a----        1/4/2024  3:22 a. m.          59904 wecapi.dll
-a----        1/4/2024  3:22 a. m.          84992 wecutil.exe
-a----      13/8/2025  10:55 a. m.         832112 wer.dll
-a----      13/8/2025  10:55 a. m.          41984 werdiagcontroller.dll
-a----      13/8/2025  10:55 a. m.          27904 WerEnc.dll
-a----      13/8/2025  10:55 a. m.         188000 weretw.dll
-a----      13/8/2025  10:55 a. m.         548768 WerFault.exe
-a----      13/8/2025  10:55 a. m.         175160 WerFaultSecure.exe
-a----      13/8/2025  10:55 a. m.         250240 wermgr.exe
-a----       28/2/2025  8:24 a. m.         196096 werui.dll
-a----      18/5/2025  10:57 a. m.         261424 wevtapi.dll
-a----       28/2/2025  8:24 a. m.          81920 wevtfwd.dll
-a----       28/2/2025  8:23 a. m.         205824 wevtutil.exe
-a----      13/8/2025  10:55 a. m.         142336 wextract.exe
-a----        1/4/2024  3:22 a. m.         115109 WF.msc
-a----       28/2/2025  8:24 a. m.          23040 wfapigp.dll
-a----       28/2/2025  8:24 a. m.          35328 wfdprov.dll
-a----       28/2/2025  8:24 a. m.          69632 WfHC.dll
-a----        1/4/2024  3:22 a. m.          34304 where.exe
-a----       28/2/2025  8:23 a. m.          37752 whhelper.dll
-a----       28/2/2025  8:24 a. m.          64000 whoami.exe
-a----       28/2/2025  8:24 a. m.          84992 wiaacmgr.exe
-a----       28/2/2025  8:24 a. m.         701952 wiaaut.dll
-a----        1/4/2024  3:22 a. m.         166912 wiadefui.dll
-a----        1/4/2024  3:22 a. m.         150528 wiadss.dll
-a----        1/4/2024  3:22 a. m.          90624 wiascanprofiles.dll
-a----       28/2/2025  8:24 a. m.          69120 wiashext.dll
-a----       28/2/2025  8:24 a. m.          15360 wiatrace.dll
-a----      18/5/2025  10:58 a. m.         327168 WiFiDisplay.dll
-a----        1/4/2024  3:22 a. m.           2428 WimBootCompress.ini
-a----      13/8/2025  10:55 a. m.         682880 wimgapi.dll
-a----      13/8/2025  10:55 a. m.         105896 win32u.dll
-a----      13/8/2025  10:55 a. m.         193536 winbio.dll
-a----      17/6/2025  10:27 a. m.          68096 winbioext.dll
-a----      18/5/2025  10:57 a. m.         186576 winbrand.dll
-a----      18/5/2025  10:57 a. m.         319488 wincorlib.dll
-a----      18/5/2025  10:57 a. m.          59904 wincredprovider.dll
-a----        8/7/2025  4:26 p. m.         200704 wincredui.dll
-a----      18/5/2025  10:57 a. m.        1290832 WindowManagementAPI.dll
-a----      18/5/2025  10:57 a. m.         607232 Windows.AccountsControl.dll
-a----        1/4/2024  3:22 a. m.        1045432 Windows.AI.MachineLearning.dll
-a----        1/4/2024  3:22 a. m.          92672 Windows.AI.MachineLearning.Preview.dll
-a----       28/2/2025  8:24 a. m.         107520 Windows.ApplicationModel.Background.SystemEventsBroker.dll
-a----        1/4/2024  3:22 a. m.          30720 Windows.ApplicationModel.Background.TimeBroker.dll
-a----       28/2/2025  8:24 a. m.        1006592 Windows.ApplicationModel.ConversationalAgent.dll
-a----       28/2/2025  8:24 a. m.          30720 windows.applicationmodel.conversationalagent.internal.proxystub.dll
-a----       28/2/2025  8:24 a. m.          51712 windows.applicationmodel.conversationalagent.proxystub.dll
-a----       28/2/2025  8:23 a. m.         142848 Windows.ApplicationModel.Core.dll
-a----        8/7/2025  4:26 p. m.         600240 windows.applicationmodel.datatransfer.dll
-a----      13/8/2025  10:55 a. m.         714336 Windows.ApplicationModel.dll
-a----      18/5/2025  10:57 a. m.         379392 Windows.ApplicationModel.LockScreen.dll
-a----      13/8/2025  10:55 a. m.        1985936 Windows.ApplicationModel.Store.dll
-a----       28/2/2025  8:24 a. m.          44032 Windows.ApplicationModel.Store.Preview.DOSettings.dll
-a----      18/5/2025  10:58 a. m.         246272 Windows.ApplicationModel.Store.TestingFramework.dll
-a----        8/7/2025  4:26 p. m.         395264 Windows.ApplicationModel.Wallet.dll
-a----      13/8/2025  10:55 a. m.        5634560 Windows.Data.Pdf.dll
-a----      18/5/2025  10:57 a. m.          61440 Windows.Devices.Background.dll
-a----       28/2/2025  8:24 a. m.          11776 Windows.Devices.Background.ps.dll
-a----      13/8/2025  10:55 a. m.        1572352 Windows.Devices.Bluetooth.dll
-a----      18/5/2025  10:57 a. m.          79872 Windows.Devices.Custom.dll
-a----       28/2/2025  8:24 a. m.          12288 Windows.Devices.Custom.ps.dll
-a----      17/6/2025  10:26 a. m.         587904 Windows.Devices.Enumeration.dll
-a----        1/4/2024  3:22 a. m.         118784 Windows.Devices.Haptics.dll
-a----      13/8/2025  10:55 a. m.         205824 Windows.Devices.HumanInterfaceDevice.dll
-a----      13/8/2025  10:55 a. m.         488448 Windows.Devices.Lights.dll
-a----      17/6/2025  10:26 a. m.         318464 Windows.Devices.LowLevel.dll
-a----      17/6/2025  10:26 a. m.         316416 Windows.Devices.Midi.dll
-a----      13/8/2025  10:55 a. m.        2132992 Windows.Devices.Perception.dll
-a----      18/5/2025  10:57 a. m.         337408 Windows.Devices.Picker.dll
-a----      17/6/2025  10:26 a. m.        1197056 Windows.Devices.PointOfService.dll
-a----      17/6/2025  10:26 a. m.          53760 Windows.Devices.Portable.dll
-a----       14/3/2025  7:57 p. m.          65536 Windows.Devices.Printers.dll
-a----        1/4/2024  3:22 a. m.          36864 Windows.Devices.Printers.Extensions.dll
-a----       28/2/2025  8:24 a. m.         164352 Windows.Devices.Radios.dll
-a----        1/4/2024  3:22 a. m.         153600 Windows.Devices.Scanners.dll
-a----      13/8/2025  10:55 a. m.        1176120 Windows.Devices.Sensors.dll
-a----      17/6/2025  10:26 a. m.         110080 Windows.Devices.SerialCommunication.dll
-a----      13/8/2025  10:55 a. m.         505856 Windows.Devices.SmartCards.dll
-a----       14/3/2025  7:57 p. m.         389120 Windows.Devices.SmartCards.Phone.dll
-a----      13/8/2025  10:55 a. m.         220672 Windows.Devices.Usb.dll
-a----      18/5/2025  10:57 a. m.         272384 Windows.Devices.WiFi.dll
-a----      17/6/2025  10:26 a. m.         352256 Windows.Devices.WiFiDirect.dll
-a----        8/7/2025  4:26 p. m.         248832 Windows.Energy.dll
-a----      13/8/2025  10:55 a. m.         599040 Windows.FileExplorer.Common.dll
-a----      13/8/2025  10:55 a. m.         642560 Windows.Gaming.Input.dll
-a----      18/5/2025  10:58 a. m.         278528 Windows.Gaming.Preview.dll
-a----        1/4/2024  3:22 a. m.          69632 Windows.Gaming.UI.GameBar.dll
-a----      17/6/2025  10:27 a. m.         274944 Windows.Gaming.XboxLive.Storage.dll
-a----      13/8/2025  10:55 a. m.        1312768 Windows.Globalization.dll
-a----        1/4/2024  3:22 a. m.          50688 Windows.Globalization.Fontgroups.dll
-a----       28/2/2025  8:24 a. m.         678912 Windows.Globalization.PhoneNumberFormatting.dll
-a----      13/8/2025  10:55 a. m.         167872 Windows.Graphics.Display.BrightnessOverride.dll
-a----        8/7/2025  4:26 p. m.         361632 Windows.Graphics.Display.DisplayEnhancementOverride.dll
-a----       28/2/2025  8:24 a. m.         511968 Windows.Graphics.dll
-a----      18/5/2025  10:58 a. m.        1228288 Windows.Graphics.Printing.3D.dll
-a----      13/8/2025  10:55 a. m.         646656 Windows.Graphics.Printing.dll
-a----        8/7/2025  4:26 p. m.          79872 Windows.Graphics.Printing.ProtectedPrint.dll
-a----      13/8/2025  10:55 a. m.        1315840 Windows.Graphics.Printing.Workflow.dll
-a----      13/8/2025  10:55 a. m.          12800 Windows.Graphics.Printing.Workflow.Native.dll
-a----      13/8/2025  10:55 a. m.         467456 Windows.Internal.Devices.Bluetooth.dll
-a----        8/7/2025  4:26 p. m.         258048 Windows.Internal.Devices.Sensors.dll
-a----      13/8/2025  10:55 a. m.         359424 Windows.Internal.Graphics.Display.DisplayColorManagement.dll
-a----        1/4/2024  3:22 a. m.         159232 Windows.Internal.Graphics.Display.DisplayEnhancementManagement.dll
-a----      13/8/2025  10:55 a. m.         959488 Windows.Internal.Management.dll
-a----        1/4/2024  3:22 a. m.          43008 Windows.Internal.SecurityMitigationsBroker.dll
-a----      18/5/2025  10:57 a. m.          67584 windows.internal.shellcommon.AccountsControlExperience.dll
-a----        1/4/2024  3:22 a. m.          57344 windows.internal.shellcommon.AppResolverModal.dll
-a----        1/4/2024  3:22 a. m.          37888 Windows.Internal.ShellCommon.PrintExperience.dll
-a----       28/2/2025  8:23 a. m.          54784 windows.internal.shellcommon.TokenBrokerModal.dll
-a----      13/8/2025  10:55 a. m.         413184 Windows.Internal.UI.Dialogs.dll
-a----      13/8/2025  10:55 a. m.          82432 Windows.Internal.UI.Logon.ProxyStub.dll
-a----      17/6/2025  10:27 a. m.         338944 Windows.Internal.UI.Shell.WindowTabManager.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.Management.EnrollmentStatusTracking.ConfigProvider.dll
-a----      18/5/2025  10:58 a. m.         280064 Windows.Management.InprocObjects.dll
-a----      18/5/2025  10:58 a. m.         106496 Windows.Management.ModernDeployment.ConfigProviders.dll
-a----      18/5/2025  10:58 a. m.        1172992 Windows.Management.Service.dll
-a----      18/5/2025  10:58 a. m.         144304 Windows.Management.Workplace.dll
-a----        1/4/2024  3:22 a. m.          28672 Windows.Management.Workplace.WorkplaceSettings.dll
-a----        8/7/2025  4:26 p. m.         953856 Windows.Media.Audio.dll
-a----      13/8/2025  10:55 a. m.         755712 Windows.Media.BackgroundMediaPlayback.dll
-a----        1/4/2024  3:22 a. m.          15360 Windows.Media.BackgroundPlayback.exe
-a----      13/8/2025  10:55 a. m.         598160 Windows.Media.Devices.dll
-a----      13/8/2025  10:55 a. m.        5270464 Windows.Media.dll
-a----      17/6/2025  10:26 a. m.        1024000 Windows.Media.Editing.dll
-a----        8/7/2025  4:27 p. m.        1235456 Windows.Media.FaceAnalysis.dll
-a----        8/7/2025  4:26 p. m.         506880 Windows.Media.Import.dll
-a----      13/8/2025  10:55 a. m.         485560 Windows.Media.MediaControl.dll
-a----       28/2/2025  8:24 a. m.         701440 Windows.Media.Ocr.dll
-a----      13/8/2025  10:55 a. m.         753664 Windows.Media.Playback.BackgroundMediaPlayer.dll
-a----      13/8/2025  10:55 a. m.         736768 Windows.Media.Playback.MediaPlayer.dll
-a----        1/4/2024  3:22 a. m.          37376 Windows.Media.Playback.ProxyStub.dll
-a----      13/8/2025  10:55 a. m.        8044640 Windows.Media.Protection.PlayReady.dll
-a----      13/8/2025  10:55 a. m.        1332624 Windows.Media.Speech.dll
-a----        8/7/2025  4:26 p. m.         875520 Windows.Media.Streaming.dll
-a----       1/4/2024  12:30 p. m.          79360 Windows.Media.Streaming.ps.dll
-a----      18/5/2025  10:58 a. m.          84480 Windows.Networking.BackgroundTransfer.BackgroundManagerPolicy.dll
-a----      18/5/2025  10:58 a. m.         887296 Windows.Networking.BackgroundTransfer.dll
-a----      13/8/2025  10:55 a. m.         593920 Windows.Networking.Connectivity.dll
-a----      18/5/2025  10:58 a. m.         690176 Windows.Networking.dll
-a----      13/8/2025  10:55 a. m.         142336 Windows.Networking.HostName.dll
-a----       28/2/2025  8:24 a. m.         292352 Windows.Networking.NetworkOperators.ESim.dll
-a----       28/2/2025  8:23 a. m.         115200 Windows.Networking.NetworkOperators.HotspotAuthentication.dll
-a----        1/4/2024  3:22 a. m.         328192 Windows.Networking.Proximity.dll
-a----        1/4/2024  3:22 a. m.          82432 Windows.Networking.ServiceDiscovery.Dnssd.dll
-a----        8/7/2025  4:26 p. m.         109568 Windows.Networking.Sockets.PushEnabledApplication.dll
-a----      13/8/2025  10:55 a. m.         880640 Windows.Networking.Vpn.dll
-a----        1/4/2024  3:22 a. m.          27648 Windows.Networking.XboxLive.ProxyStub.dll
-a----      18/5/2025  10:58 a. m.         376320 Windows.Payments.dll
-a----       28/2/2025  8:24 a. m.         490208 Windows.Perception.Stub.dll
-a----      18/5/2025  10:58 a. m.         181248 Windows.Security.Authentication.Identity.Provider.dll
-a----        8/7/2025  4:26 p. m.         699904 Windows.Security.Authentication.OnlineId.dll
-a----        8/7/2025  4:26 p. m.         970752 Windows.Security.Authentication.Web.Core.dll
-a----       28/2/2025  8:23 a. m.          88896 Windows.Security.Credentials.UI.CredentialPicker.dll
-a----       28/2/2025  8:23 a. m.         111616 Windows.Security.Credentials.UI.UserConsentVerifier.dll
-a----        1/4/2024  3:22 a. m.          84896 Windows.Security.Integrity.dll
-a----      13/8/2025  10:55 a. m.         812928 Windows.Services.TargetedContent.dll
-a----       28/2/2025  8:24 a. m.          96608 Windows.Shell.ServiceHostBuilder.dll
-a----      13/8/2025  10:55 a. m.        4730144 Windows.StateRepository.dll
-a----      13/8/2025  10:55 a. m.         116128 Windows.StateRepositoryBroker.dll
-a----      13/8/2025  10:55 a. m.         250600 Windows.StateRepositoryClient.dll
-a----      13/8/2025  10:55 a. m.          75992 Windows.StateRepositoryCore.dll
-a----      13/8/2025  10:55 a. m.         316632 Windows.StateRepositoryPS.dll
-a----      13/8/2025  10:55 a. m.         339456 Windows.StateRepositoryUpgrade.dll
-a----      13/8/2025  10:55 a. m.         298624 Windows.Storage.ApplicationData.dll
-a----        1/4/2024  3:22 a. m.         144384 Windows.Storage.Compression.dll
-a----      13/8/2025  10:55 a. m.        7225392 windows.storage.dll
-a----        8/7/2025  4:26 p. m.         184448 Windows.Storage.OneCore.dll
-a----      13/8/2025  10:55 a. m.        1040384 Windows.Storage.Search.dll
-a----      17/6/2025  10:27 a. m.         287232 Windows.System.Diagnostics.dll
-a----        1/4/2024  3:22 a. m.          46592 Windows.System.Diagnostics.Telemetry.PlatformTelemetryClient.dll
-a----        1/4/2024  3:22 a. m.          60416 Windows.System.Diagnostics.TraceReporting.PlatformDiagnosticActions.d
                                                  ll
-a----      13/8/2025  10:55 a. m.        1232904 Windows.System.Launcher.dll
-a----      17/6/2025  10:26 a. m.         175696 Windows.System.Profile.HardwareId.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.System.Profile.PlatformDiagnosticsAndUsageDataSettings.dll
-a----       28/2/2025  8:24 a. m.         134656 Windows.System.Profile.RetailInfo.dll
-a----        1/4/2024  3:22 a. m.          48640 Windows.System.Profile.SystemId.dll
-a----      18/5/2025  10:58 a. m.          44544 Windows.System.Profile.SystemManufacturers.dll
-a----        1/4/2024  3:22 a. m.          17920 Windows.System.RemoteDesktop.dll
-a----      17/6/2025  10:27 a. m.         225792 Windows.System.SystemManagement.dll
-a----        1/4/2024  3:22 a. m.          73728 Windows.System.UserDeviceAssociation.dll
-a----      18/5/2025  10:58 a. m.          70656 Windows.System.UserProfile.DiagnosticsSettings.dll
-a----      13/8/2025  10:54 a. m.         291328 Windows.UI.Accessibility.dll
-a----      13/8/2025  10:55 a. m.        1121280 Windows.UI.Core.TextInput.dll
-a----      13/8/2025  10:55 a. m.        5171200 Windows.UI.Cred.dll
-a----      13/8/2025  10:55 a. m.         334336 Windows.UI.CredDialogController.dll
-a----      13/8/2025  10:55 a. m.        1110488 Windows.UI.dll
-a----      13/8/2025  10:55 a. m.        1232384 Windows.UI.FileExplorer.dll
-a----      13/8/2025  10:55 a. m.        1120256 Windows.UI.Immersive.dll
-a----        1/4/2024  3:22 a. m.        3642368 Windows.UI.Input.Inking.Analysis.dll
-a----      13/8/2025  10:55 a. m.        1435136 Windows.UI.Input.Inking.dll
-a----      18/5/2025  10:58 a. m.         749056 Windows.UI.Search.dll
-a----      17/6/2025  10:27 a. m.        3509760 Windows.UI.Xaml.Controls.dll
-a----      13/8/2025  10:55 a. m.       14861824 Windows.UI.Xaml.dll
-a----       14/3/2025  7:58 p. m.         775680 Windows.UI.Xaml.InkControls.dll
-a----        8/7/2025  4:26 p. m.        1232896 Windows.UI.Xaml.Maps.dll
-a----        8/7/2025  4:26 p. m.         965120 Windows.UI.Xaml.Phone.dll
-a----      13/8/2025  10:55 a. m.         210944 Windows.UI.XamlHost.dll
-a----       28/2/2025  8:24 a. m.          56320 Windows.WARP.JITService.exe
-a----       28/2/2025  8:24 a. m.         161792 Windows.Web.Diagnostics.dll
-a----       28/2/2025  8:23 a. m.         475648 Windows.Web.dll
-a----        8/7/2025  4:26 p. m.         952832 Windows.Web.Http.dll
-a----      13/8/2025  10:55 a. m.        2020616 WindowsCodecs.dll
-a----      13/8/2025  10:55 a. m.         276992 WindowsCodecsExt.dll
-a----      18/5/2025  10:57 a. m.         118784 WindowsDefaultHeatProcessor.dll
-a----      13/8/2025  10:55 a. m.         158080 windowsdefenderapplicationguardcsp.dll
-a----      18/5/2025  10:58 a. m.         227840 windowslivelogin.dll
-a----      18/5/2025  10:58 a. m.          64640 WindowsManagementServiceWinRt.ProxyStub.dll
-a----      18/5/2025  10:57 a. m.         982528 windowsperformancerecordercontrol.dll
-a----      13/8/2025  10:55 a. m.        5027840 windowsudk.shellcommon.dll
-a----      18/5/2025  10:57 a. m.          55296 WinFax.dll
-a----      13/8/2025  10:55 a. m.         895640 winhttp.dll
-a----       28/2/2025  8:24 a. m.          86016 winhttpcom.dll
-a----      13/8/2025  10:55 a. m.        2245320 wininet.dll
-a----       28/2/2025  8:24 a. m.          77072 wininetlui.dll
-a----       14/3/2025  7:58 p. m.          37832 wininitext.dll
-a----       28/2/2025  8:24 a. m.         382464 winipcfile.dll
-a----       28/2/2025  8:24 a. m.         822784 winipcsecproc.dll
-a----        1/4/2024  3:22 a. m.          70656 winipsec.dll
-a----        8/7/2025  4:26 p. m.         157184 Winlangdb.dll
-a----        1/4/2024  3:22 a. m.          35328 winml.dll
-a----      17/6/2025  10:26 a. m.         195864 winmm.dll
-a----      13/8/2025  10:55 a. m.         119384 winmmbase.dll
-a----      17/6/2025  10:26 a. m.        1743360 winmsipc.dll
-a----        1/4/2024  3:22 a. m.          74240 WinMsoIrmProtector.dll
-a----        8/7/2025  4:26 p. m.          20992 winnlsres.dll
-a----      13/8/2025  10:55 a. m.          35208 winnsi.dll
-a----        1/4/2024  3:22 a. m.          70144 WinOpcIrmProtector.dll
-a----        1/4/2024  3:22 a. m.             33 winrm.cmd
-a----        1/4/2024  3:22 a. m.         204072 winrm.vbs
-a----       28/2/2025  8:23 a. m.          46112 winrnr.dll
-a----        1/4/2024  3:22 a. m.          44544 winrs.exe
-a----        1/4/2024  3:22 a. m.         101888 winrscmd.dll
-a----        1/4/2024  3:22 a. m.          25088 winrshost.exe
-a----        1/4/2024  3:22 a. m.           2048 winrsmgr.dll
-a----        1/4/2024  3:22 a. m.           9728 winrssrv.dll
-a----        1/4/2024  3:22 a. m.          17408 WinRTNetMUAHostServer.exe
-a----        1/4/2024  3:22 a. m.         128512 WinRtTracing.dll
-a----      18/5/2025  10:58 a. m.         322560 WinSATAPI.dll
-a----       28/2/2025  8:24 a. m.         210432 WinSCard.dll
-a----        1/4/2024  3:22 a. m.          16384 winshfhc.dll
-a----      13/8/2025  10:55 a. m.         319488 winsku.dll
-a----      13/8/2025  10:55 a. m.         566784 winspool.drv
-a----      18/5/2025  10:58 a. m.         838912 winsqlite3.dll
-a----        1/4/2024  3:22 a. m.          18432 WINSRPC.DLL
-a----      13/8/2025  10:55 a. m.         322856 winsta.dll
-a----        1/4/2024  3:22 a. m.         697344 WinSync.dll
-a----        1/4/2024  3:22 a. m.         191488 WinSyncMetastore.dll
-a----        1/4/2024  3:22 a. m.         114176 WinSyncProviders.dll
-a----      13/8/2025  10:55 a. m.         424624 wintrust.dll
-a----      13/8/2025  10:55 a. m.        1055240 WinTypes.dll
-a----      17/6/2025  10:27 a. m.          87040 WinUICohabitation.dll
-a----        1/4/2024  3:22 a. m.          25600 winusb.dll
-a----        1/4/2024  3:22 a. m.          10240 winver.exe
-a----      13/8/2025  10:55 a. m.         232960 wisp.dll
-a----       28/2/2025  8:24 a. m.          69312 wkscli.dll
-a----        1/4/2024  3:22 a. m.         110080 wkspbrokerAx.dll
-a----        1/4/2024  3:22 a. m.          18432 wksprtPS.dll
-a----      13/8/2025  10:55 a. m.         454040 wlanapi.dll
-a----      13/8/2025  10:55 a. m.         338432 wlancfg.dll
-a----        1/4/2024  3:22 a. m.         191488 wlandlg.dll
-a----      17/6/2025  10:27 a. m.          99328 wlanext.exe
-a----      13/8/2025  10:55 a. m.         332288 wlangpui.dll
-a----       28/2/2025  8:24 a. m.          17920 wlanhlp.dll
-a----        1/4/2024  3:22 a. m.         726528 wlanpref.dll
-a----      17/6/2025  10:27 a. m.         370176 wlanui.dll
-a----        1/4/2024  3:22 a. m.           3072 wlanutil.dll
-a----      13/8/2025  10:55 a. m.         401920 Wldap32.dll
-a----      13/8/2025  10:55 a. m.         370848 wldp.dll
-a----      13/8/2025  10:55 a. m.         133120 wlgpclnt.dll
-a----      18/5/2025  10:58 a. m.         563712 wlidcli.dll
-a----      18/5/2025  10:58 a. m.         242688 wlidcredprov.dll
-a----        1/4/2024  3:22 a. m.         100864 wlidfdp.dll
-a----       28/2/2025  8:23 a. m.          73728 wlidnsp.dll
-a----      17/6/2025  10:27 a. m.         539136 wlidprov.dll
-a----        1/4/2024  3:22 a. m.          30208 wlidres.dll
-a----        8/7/2025  4:26 p. m.         668432 WMADMOD.DLL
-a----        8/7/2025  4:26 p. m.         706576 WMADMOE.DLL
-a----       1/4/2024  12:30 p. m.         263464 WMASF.DLL
-a----      18/5/2025  10:58 a. m.          12288 wmcodecdspps.dll
-a----       1/4/2024  12:30 p. m.          35328 wmdmlog.dll
-a----       1/4/2024  12:30 p. m.          39936 wmdmps.dll
-a----        1/4/2024  3:22 a. m.           5632 wmdrmsdk.dll
-a----      17/6/2025  10:26 a. m.           2560 wmerror.dll
-a----        1/4/2024  3:22 a. m.           5120 wmi.dll
-a----        1/4/2024  3:22 a. m.          41472 wmiclnt.dll
-a----        1/4/2024  3:22 a. m.         138240 wmidcom.dll
-a----      18/5/2025  10:58 a. m.         157696 wmidx.dll
-a----        1/4/2024  3:22 a. m.          24576 wmiprop.dll
-a----        1/4/2024  3:22 a. m.         160768 wmitomi.dll
-a----       28/2/2025  8:24 a. m.        1138688 WMNetMgr.dll
-a----      13/8/2025  10:55 a. m.        9494528 wmp.dll
-a----       28/2/2025  8:24 a. m.         181248 wmpdxm.dll
-a----       28/2/2025  8:24 a. m.         238168 wmpeffects.dll
-a----      17/6/2025  10:26 a. m.         371200 WMPhoto.dll
-a----       28/2/2025  8:24 a. m.           2560 wmploc.DLL
-a----      18/5/2025  10:58 a. m.         120928 wmpps.dll
-a----       31/3/2024  4:23 p. m.         109568 wmpshell.dll
-a----       28/2/2025  8:24 a. m.          16384 wmsgapi.dll
-a----      17/6/2025  10:27 a. m.         866816 WMSPDMOD.DLL
-a----        8/7/2025  4:26 p. m.        1114112 WMSPDMOE.DLL
-a----      17/6/2025  10:26 a. m.        1901816 WMVCORE.DLL
-a----      13/8/2025  10:55 a. m.        2307800 WMVDECOD.DLL
-a----       1/4/2024  12:30 p. m.         188416 wmvdspa.dll
-a----        8/7/2025  4:26 p. m.        2136272 WMVENCOD.DLL
-a----        8/7/2025  4:26 p. m.         291928 WMVSDECD.DLL
-a----        8/7/2025  4:26 p. m.         401920 WMVSENCD.DLL
-a----        8/7/2025  4:26 p. m.         705024 WMVXENCD.DLL
-a----        1/4/2024  3:22 a. m.          29696 WofUtil.dll
-a----        8/7/2025  4:26 p. m.          59904 WordBreakers.dll
-a----      17/6/2025  10:26 a. m.          61952 WorkFoldersRes.dll
-a----      17/6/2025  10:27 a. m.           6144 wow32.dll
-a----       28/2/2025  8:24 a. m.          18432 wowreg32.exe
-a----      13/8/2025  10:55 a. m.        1255936 Wpc.dll
-a----      18/5/2025  10:58 a. m.         653824 WpcWebFilter.dll
-a----      13/8/2025  10:55 a. m.         580608 wpdshext.dll
-a----       28/2/2025  8:24 a. m.          29696 WPDShextAutoplay.exe
-a----       28/2/2025  8:24 a. m.          58880 WPDShServiceObj.dll
-a----       28/2/2025  8:24 a. m.         339968 WPDSp.dll
-a----      13/8/2025  10:55 a. m.        1060864 wpnapps.dll
-a----      13/8/2025  10:55 a. m.         339456 wpnclient.dll
-a----        1/4/2024  3:22 a. m.          11776 WpPortingLibrary.dll
-a----        1/4/2024  3:22 a. m.           4096 ws2help.dll
-a----      13/8/2025  10:55 a. m.         392064 ws2_32.dll
-a----       28/2/2025  8:24 a. m.           8192 wscadminui.exe
-a----      18/5/2025  10:58 a. m.         227848 wscapi.dll
-a----       14/3/2025  7:58 p. m.         180736 wscinterop.dll
-a----       28/2/2025  8:24 a. m.          26112 wscisvif.dll
-a----        1/4/2024  3:22 a. m.          12288 WSClient.dll
-a----       28/2/2025  8:24 a. m.          11264 wscproxystub.dll
-a----      13/8/2025  10:55 a. m.         185344 wscript.exe
-a----       28/2/2025  8:24 a. m.          70656 wscui.cpl
-a----      13/8/2025  10:55 a. m.         627712 WSDApi.dll
-a----      13/8/2025  10:55 a. m.          79360 wsdchngr.dll
-a----        1/4/2024  3:22 a. m.          21504 WsdProviderUtil.dll
-a----      13/8/2025  10:55 a. m.         581120 wsecedit.dll
-a----      18/5/2025  10:57 a. m.          81920 wshbth.dll
-a----       28/2/2025  8:24 a. m.          22016 wshcon.dll
-a----        8/7/2025  4:26 p. m.          16896 wshelper.dll
-a----      13/8/2025  10:55 a. m.          67584 wshext.dll
-a----        1/4/2024  3:22 a. m.          18040 wshhyperv.dll
-a----        1/4/2024  3:22 a. m.          11264 wship6.dll
-a----      13/8/2025  10:55 a. m.         110592 wshom.ocx
-a----        1/4/2024  3:22 a. m.          16384 wshqos.dll
-a----       28/2/2025  8:24 a. m.          15360 wshrm.dll
-a----        1/4/2024  3:22 a. m.          10752 WSHTCPIP.DLL
-a----        1/4/2024  3:22 a. m.          19712 wshunix.dll
-a----      17/6/2025  10:27 a. m.          27136 WsmAgent.dll
-a----        1/4/2024  3:22 a. m.           4675 wsmanconfig_schema.xml
-a----      17/6/2025  10:27 a. m.          37376 WSManHTTPConfig.exe
-a----      17/6/2025  10:27 a. m.          70656 WSManMigrationPlugin.dll
-a----       28/2/2025  8:24 a. m.         147968 WsmAuto.dll
-a----      17/6/2025  10:27 a. m.          10240 wsmplpxy.dll
-a----       28/2/2025  8:24 a. m.          38912 wsmprovhost.exe
-a----        1/4/2024  3:22 a. m.           1559 WsmPty.xsl
-a----      17/6/2025  10:27 a. m.          61952 WsmRes.dll
-a----      17/6/2025  10:27 a. m.        2342400 WsmSvc.dll
-a----        1/4/2024  3:22 a. m.           2426 WsmTxt.xsl
-a----       28/2/2025  8:24 a. m.         242176 WsmWmiPl.dll
-a----        1/4/2024  3:22 a. m.          53760 wsnmp32.dll
-a----        1/4/2024  3:22 a. m.          16384 wsock32.dll
-a----      13/8/2025  10:55 a. m.        1484672 wsp_fs.dll
-a----      13/8/2025  10:55 a. m.        1278848 wsp_health.dll
-a----       28/2/2025  8:24 a. m.         724424 wsp_sr.dll
-a----        1/4/2024  3:22 a. m.          83872 WSTPager.ax
-a----        8/7/2025  4:26 p. m.          51104 wtdccm.dll
-a----        1/4/2024  3:22 a. m.          26544 wtdsensor.dll
-a----      13/8/2025  10:55 a. m.          57912 wtsapi32.dll
-a----      13/8/2025  10:55 a. m.         205200 wuapi.dll
-a----        8/7/2025  4:26 p. m.         275968 wuceffects.dll
-a----        1/4/2024  3:22 a. m.          59904 wudriver.dll
-a----      18/5/2025  10:58 a. m.         119712 wups.dll
-a----      13/8/2025  10:55 a. m.         223744 wusa.exe
-a----      13/8/2025  10:55 a. m.         263592 wusys.dll
-a----       28/2/2025  8:24 a. m.         471552 wvc.dll
-a----      13/8/2025  10:55 a. m.         423936 WwaApi.dll
-a----        1/4/2024  3:22 a. m.          35328 WwaExt.dll
-a----      18/5/2025  10:58 a. m.         910768 WWAHost.exe
-a----       28/2/2025  8:24 a. m.         417368 WWanAPI.dll
-a----      13/8/2025  10:55 a. m.         169984 wwancfg.dll
-a----        1/4/2024  3:22 a. m.           3865 WwanFeatureTests.xml
-a----        1/4/2024  3:22 a. m.          62976 WwanPrfl.dll
-a----        1/4/2024  3:22 a. m.         163688 wwapi.dll
-a----        3/2/2006  8:41 a. m.          14032 x3daudio1_0.dll
-a----       5/3/2007  12:42 p. m.          15128 x3daudio1_1.dll
-a----      22/10/2007  3:37 a. m.          17928 X3DAudio1_2.dll
-a----        5/3/2008  4:00 p. m.          25608 X3DAudio1_3.dll
-a----       30/5/2008  2:17 p. m.          25608 X3DAudio1_4.dll
-a----     27/10/2008  10:04 a. m.          23376 X3DAudio1_5.dll
-a----       16/3/2009  2:18 p. m.          22360 X3DAudio1_6.dll
-a----       4/2/2010  10:01 a. m.          22360 X3DAudio1_7.dll
-a----        3/2/2006  8:42 a. m.         230096 xactengine2_0.dll
-a----      31/3/2006  12:39 p. m.         229584 xactengine2_1.dll
-a----      22/10/2007  3:39 a. m.         267272 xactengine2_10.dll
-a----       31/5/2006  7:24 a. m.         230168 xactengine2_2.dll
-a----       28/7/2006  9:30 a. m.         236824 xactengine2_3.dll
-a----       28/9/2006  4:05 p. m.         237848 xactengine2_4.dll
-a----      8/12/2006  12:02 p. m.         251672 xactengine2_5.dll
-a----       24/1/2007  3:27 p. m.         255848 xactengine2_6.dll
-a----        4/4/2007  6:55 p. m.         261480 xactengine2_7.dll
-a----       20/6/2007  8:46 p. m.         266088 xactengine2_8.dll
-a----      20/7/2007  12:57 a. m.         267112 xactengine2_9.dll
-a----        5/3/2008  4:03 p. m.         238088 xactengine3_0.dll
-a----       30/5/2008  2:18 p. m.         238088 xactengine3_1.dll
-a----      31/7/2008  10:41 a. m.         238088 xactengine3_2.dll
-a----     27/10/2008  10:04 a. m.         235856 xactengine3_3.dll
-a----       16/3/2009  2:18 p. m.         235352 xactengine3_4.dll
-a----        4/9/2009  5:44 p. m.         238936 xactengine3_5.dll
-a----       4/2/2010  10:01 a. m.         238936 xactengine3_6.dll
-a----        2/6/2010  4:55 a. m.         239960 xactengine3_7.dll
-a----       30/5/2008  2:17 p. m.          65032 XAPOFX1_0.dll
-a----      31/7/2008  10:41 a. m.          68616 XAPOFX1_1.dll
-a----     27/10/2008  10:04 a. m.          70992 XAPOFX1_2.dll
-a----        4/9/2009  5:44 p. m.          69464 XAPOFX1_3.dll
-a----       4/2/2010  10:01 a. m.          74072 XAPOFX1_4.dll
-a----        2/6/2010  4:55 a. m.          74072 XAPOFX1_5.dll
-a----        5/3/2008  4:03 p. m.         479752 XAudio2_0.dll
-a----       30/5/2008  2:19 p. m.         507400 XAudio2_1.dll
-a----      31/7/2008  10:40 a. m.         509448 XAudio2_2.dll
-a----     27/10/2008  10:04 a. m.         514384 XAudio2_3.dll
-a----       16/3/2009  2:18 p. m.         517448 XAudio2_4.dll
-a----        4/9/2009  5:44 p. m.         515416 XAudio2_5.dll
-a----       4/2/2010  10:01 a. m.         528216 XAudio2_6.dll
-a----        2/6/2010  4:55 a. m.         527192 XAudio2_7.dll
-a----        1/4/2024  3:22 a. m.           3584 XAudio2_8.dll
-a----        8/7/2025  4:26 p. m.         634880 XAudio2_9.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthManagerProxy.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthTokenBrokerExt.dll
-a----      17/6/2025  10:27 a. m.          23552 XblGameSaveProxy.dll
-a----        1/4/2024  3:22 a. m.          73216 xboxgipsynthetic.dll
-a----        1/4/2024  3:22 a. m.          44544 xcopy.exe
-a----      31/3/2006  12:39 p. m.          62672 xinput1_1.dll
-a----       28/7/2006  9:30 a. m.          62744 xinput1_2.dll
-a----        4/4/2007  6:53 p. m.          81768 xinput1_3.dll
-a----        1/4/2024  3:22 a. m.          37888 XInput1_4.dll
-a----        1/4/2024  3:22 a. m.           9216 XInput9_1_0.dll
-a----      13/8/2025  10:55 a. m.          84992 XInputUap.dll
-a----      13/8/2025  10:55 a. m.         106400 xmlfilter.dll
-a----      13/8/2025  10:55 a. m.         231416 xmllite.dll
-a----        1/4/2024  3:22 a. m.          26112 xmlprovi.dll
-a----      13/8/2025  10:55 a. m.         122880 xolehlp.dll
-a----      18/5/2025  10:58 a. m.         295424 XpsDocumentTargetPrint.dll
-a----       14/3/2025  7:57 p. m.         347648 XpsGdiConverter.dll
-a----      13/8/2025  10:55 a. m.        1031680 XpsPrint.dll
-a----       28/2/2025  8:24 a. m.         257536 xpspushlayer.dll
-a----        1/4/2024  3:22 a. m.        1115648 XpsRasterService.dll
-a----      13/8/2025  10:55 a. m.        1928704 xpsservices.dll
-a----      17/6/2025  10:26 a. m.         165888 XpsToPclmConverter.dll
-a----      17/6/2025  10:26 a. m.          76800 XpsToPwgrConverter.dll
-a----      17/6/2025  10:26 a. m.          66048 XpsToTiffConverter.dll
-a----        1/4/2024  3:22 a. m.           4014 xwizard.dtd
-a----       28/2/2025  8:24 a. m.          64512 xwizard.exe
-a----       28/2/2025  8:24 a. m.         384512 xwizards.dll
-a----       28/2/2025  8:24 a. m.         109056 xwreg.dll
-a----       28/2/2025  8:24 a. m.         214016 xwtpdui.dll
-a----       28/2/2025  8:24 a. m.         126464 xwtpw32.dll
-a----       28/2/2025  8:24 a. m.          84480 zipcontainer.dll
-a----      13/8/2025  10:55 a. m.         484864 zipfldr.dll
-a----       28/2/2025  8:24 a. m.          26624 ztrace_maps.dll


PS C:\WINDOWS\system32> require('dotenv').config();
Error en la invocación del método porque [System.String] no contiene ningún método llamado 'config'.
En línea: 1 Carácter: 1
+ require('dotenv').config();
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : MethodNotFound

PS C:\WINDOWS\system32> crequire('dotenv').config();
Error en la invocación del método porque [System.String] no contiene ningún método llamado 'config'.
En línea: 1 Carácter: 1
+ crequire('dotenv').config();
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : MethodNotFound

PS C:\WINDOWS\system32> mkdir banreservas-app


    Directorio: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:38 p. m.                banreservas-app


PS C:\WINDOWS\system32> cd banreservas-app
PS C:\WINDOWS\system32\banreservas-app>
PS C:\WINDOWS\system32\banreservas-app>
PS C:\WINDOWS\system32\banreservas-app> npm init -y

npm error code ENOENT
npm error syscall scandir
npm error path C:\WINDOWS\system32\banreservas-app
npm error errno -4058
npm error enoent ENOENT: no such file or directory, scandir 'C:\WINDOWS\system32\banreservas-app'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: C:\Users\lopez la cabrita\AppData\Local\npm-cache\_logs\2025-09-16T21_38_47_746Z-debug-0.log
PS C:\WINDOWS\system32\banreservas-app>
PS C:\WINDOWS\system32\banreservas-app> mkdir banreservas-app


    Directorio: C:\WINDOWS\system32\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:39 p. m.                banreservas-app


PS C:\WINDOWS\system32\banreservas-app> cd banreservas-app
PS C:\WINDOWS\system32\banreservas-app\banreservas-app> npm init -y

npm error code ENOENT
npm error syscall scandir
npm error path C:\WINDOWS\system32\banreservas-app\banreservas-app
npm error errno -4058
npm error enoent ENOENT: no such file or directory, scandir 'C:\WINDOWS\system32\banreservas-app\banreservas-app'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: C:\Users\lopez la cabrita\AppData\Local\npm-cache\_logs\2025-09-16T21_39_43_772Z-debug-0.log
PS C:\WINDOWS\system32\banreservas-app\banreservas-app> mkdir routes


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> mkdir models


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                models


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch index.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch index.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch .env
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch .env
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch routes/auth.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch routes/auth.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch models/User.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch models/User.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> dir


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                models
d-----       16/9/2025  5:40 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> dir


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                models
d-----       16/9/2025  5:40 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> mkdir banreservas-app


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                banreservas-app


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> cd banreservas-app
PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> npm init -y

npm error code ENOENT
npm error syscall scandir
npm error path C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app
npm error errno -4058
npm error enoent ENOENT: no such file or directory, scandir 'C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: C:\Users\lopez la cabrita\AppData\Local\npm-cache\_logs\2025-09-16T21_41_08_746Z-debug-0.log
PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> mkdir routes


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:41 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> mkdir models


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:41 p. m.                models


PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> touch index.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch index.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> touch models/User.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch models/User.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> app.listen(PORT, () => console.log(`Serv"username": "tuusuario",90,< script  src = "https://unpkg.com/blip-chat-widget@1.11.*"  tipo = "texto/javascript" >
>> < / script >
>> < script >
>>     ( función  ( )  {
>>         ventana . onload  =  función  ( )  {
>>           var  constructor  =  nuevo  BlipChat ( )
>>             . withAppKey ( 'YmxpcHRlc3RjYXJkczoxOGE5NzUwYS1kZjAxLTRhNTgtODA1ZC1kY2ExYmI2NTBmZjk=' )
>>             . withButton ( {
>>               color : '#F00' ,
>>               icono :
>>                  'https://www.google.com.br/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png' ,
>>             } )
>>             . withAuth ( {
>>               tipo de autenticación : BlipChat . DEV_AUTH ,
>>               identidad del usuario : '1234567' ,
>>               contraseña de usuario : 'MTIzNDU2' ,
>>             } )
>>             . withAccount ( {
>>               nombre completo : 'John Doe' ,
>>               correo electrónico : 'johndoe@gmail.com' ,
>>               número de teléfono : '+15055034455' ,
>>               ciudad : 'Decatur' ,
>>             } )
>>             . withEventHandler ( BlipChat . ENTER_EVENT ,  function  ( )  {
>>               console . log ( 'enter' )
>>             } )
>>             . withEventHandler ( BlipChat . LEAVE_EVENT ,  function  ( )  {
>>               console . log ( 'leave' )
>>             } )
>>             . withEventHandler ( BlipChat . LOAD_EVENT ,  function  ( )  {
>>               console . log ( 'chat cargado' )
>>             } )
>>             . withEventHandler ( BlipChat . CREAR_EVENTO_DE_CUENTA , función  ( )  {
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














































































































































































































































































































































































































































































































































































































































































































































































































































































































































Windows PowerShell
Copyright (C) Microsoft Corporation. Todos los derechos reservados.

Instale la versión más reciente de PowerShell para obtener nuevas características y mejoras. https://aka.ms/PSWindows

PS C:\WINDOWS\system32> ^C
PS C:\WINDOWS\system32> dir


    Directorio: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       1/4/2024  12:27 p. m.                0409
d-----       16/8/2025  8:30 p. m.                1033
d-----       15/3/2025  5:13 p. m.                AdvancedInstallers
d-----       28/2/2025  8:26 a. m.                af-ZA
d-----       28/2/2025  8:26 a. m.                am-ET
d-----        1/4/2024  3:26 a. m.                AppLocker
d-----       28/2/2025  8:26 a. m.                ar-SA
d-----       28/2/2025  8:26 a. m.                as-IN
d-----       28/2/2025  8:26 a. m.                az-Latn-AZ
d-----       28/2/2025  8:26 a. m.                be-BY
d-----       28/2/2025  8:26 a. m.                bg-BG
d-----       28/2/2025  8:26 a. m.                bn-IN
d-----       28/2/2025  8:26 a. m.                bs-Latn-BA
d-----        1/4/2024  3:26 a. m.                Bthprops
d-----       28/2/2025  8:26 a. m.                ca-ES
d-----       28/2/2025  8:26 a. m.                ca-ES-valencia
d-----        1/4/2024  3:34 a. m.                catroot
d-----       28/2/2025  8:26 a. m.                chr-CHER-US
d-----       18/6/2025  6:31 p. m.                Com
d-----        1/4/2024  3:34 a. m.                config
d---s-        1/4/2024  3:34 a. m.                Configuration
d-----       28/2/2025  8:26 a. m.                cs-CZ
d-----       28/2/2025  8:26 a. m.                cy-GB
d-----       28/2/2025  8:26 a. m.                da-DK
d-----        1/4/2024  3:26 a. m.                DDFs
d-----       28/2/2025  8:26 a. m.                de-DE
d---s-       28/2/2025  8:29 a. m.                DiagSvcs
d-----        9/3/2025  6:55 p. m.                directx
d-----      30/8/2025  10:59 a. m.                Dism
d-----        1/4/2024  3:26 a. m.                downlevel
d-----      30/8/2025  10:59 a. m.                Drivers
d-----       1/4/2024  12:27 p. m.                DriverStore
d-----       28/2/2025  8:26 a. m.                el-GR
d-----       28/2/2025  8:19 a. m.                en
d-----       28/2/2025  8:26 a. m.                en-GB
d-----      30/8/2025  10:59 a. m.                en-US
d-----       1/4/2024  12:27 p. m.                es
d-----      30/8/2025  10:59 a. m.                es-ES
d-----      30/8/2025  10:59 a. m.                es-MX
d-----       28/2/2025  8:26 a. m.                et-EE
d-----       28/2/2025  8:26 a. m.                eu-ES
d---s-      30/8/2025  10:59 a. m.                F12
d-----       28/2/2025  8:26 a. m.                fa-IR
d-----       28/2/2025  8:26 a. m.                fi-FI
d-----       28/2/2025  8:26 a. m.                fil-PH
d-----       28/2/2025  8:26 a. m.                fr-CA
d-----       28/2/2025  8:26 a. m.                fr-FR
d-----       28/2/2025  8:19 a. m.                FxsTmp
d-----       28/2/2025  8:26 a. m.                ga-IE
d-----       28/2/2025  8:26 a. m.                gd-GB
d-----       28/2/2025  8:26 a. m.                gl-ES
d-----        1/4/2024  3:26 a. m.                GroupPolicy
d-----        1/4/2024  3:26 a. m.                GroupPolicyUsers
d-----       28/2/2025  8:26 a. m.                gu-IN
d-----       28/2/2025  8:26 a. m.                he-IL
d-----       28/2/2025  8:26 a. m.                hi-IN
d-----       28/2/2025  8:26 a. m.                hr-HR
d-----       28/2/2025  8:26 a. m.                hu-HU
d-----       28/2/2025  8:26 a. m.                hy-AM
d-----        1/4/2024  3:26 a. m.                icsxml
d-----       28/2/2025  8:26 a. m.                id-ID
d-----        1/4/2024  3:26 a. m.                IME
d-----        1/4/2024  3:26 a. m.                inetsrv
d-----        1/4/2024  3:26 a. m.                InputMethod
d-----       11/7/2025  3:31 p. m.                InstallShield
d-----        1/4/2024  3:26 a. m.                Ipmi
d-----       28/2/2025  8:26 a. m.                is-IS
d-----       28/2/2025  8:26 a. m.                it-IT
d-----       28/2/2025  8:26 a. m.                ja-JP
d-----       28/2/2025  8:26 a. m.                ka-GE
d-----        1/4/2024  3:26 a. m.                Keywords
d-----       28/2/2025  8:26 a. m.                kk-KZ
d-----       28/2/2025  8:26 a. m.                km-KH
d-----       28/2/2025  8:26 a. m.                kn-IN
d-----       28/2/2025  8:26 a. m.                ko-KR
d-----       28/2/2025  8:26 a. m.                kok-IN
d-----       28/2/2025  8:26 a. m.                lb-LU
d-----        1/4/2024  3:26 a. m.                Licenses
d-----       28/2/2025  8:26 a. m.                lo-LA
d-----       1/4/2024  12:30 p. m.                LogFiles
d-----       28/2/2025  8:26 a. m.                lt-LT
d-----       28/2/2025  8:26 a. m.                lv-LV
d---s-        1/4/2024  3:26 a. m.                lxss
d-----       1/4/2024  12:29 p. m.                MailContactsCalendarSync
d-----       28/2/2025  8:26 a. m.                mi-NZ
d-----      30/8/2025  10:59 a. m.                migration
d-----       18/6/2025  6:31 p. m.                migwiz
d-----       28/2/2025  8:26 a. m.                mk-MK
d-----       28/2/2025  8:26 a. m.                ml-IN
d-----       28/2/2025  8:26 a. m.                mr-IN
d-----       28/2/2025  8:26 a. m.                ms-MY
d-----        1/4/2024  3:26 a. m.                MSDRM
d-----        1/4/2024  3:26 a. m.                Msdtc
d-----       28/2/2025  8:26 a. m.                mt-MT
d-----       1/4/2024  12:27 p. m.                MUI
d-----       28/2/2025  8:26 a. m.                nb-NO
d-----        1/4/2024  3:26 a. m.                NDF
d-----       28/2/2025  8:26 a. m.                ne-NP
d-----        1/4/2024  3:26 a. m.                NetworkList
d-----       28/2/2025  8:26 a. m.                nl-NL
d-----       28/2/2025  8:26 a. m.                nn-NO
d---s-        1/4/2024  3:26 a. m.                Nui
d-----      30/8/2025  10:59 a. m.                oobe
d-----       28/2/2025  8:26 a. m.                or-IN
d-----       28/2/2025  8:26 a. m.                pa-IN
d-----       28/2/2025  8:26 a. m.                PerceptionSimulation
d-----       28/2/2025  8:26 a. m.                pl-PL
d-----       28/2/2025  8:19 a. m.                Printing_Admin_Scripts
d-----       28/2/2025  8:26 a. m.                pt-BR
d-----       28/2/2025  8:26 a. m.                pt-PT
d-----       28/2/2025  8:26 a. m.                qps-ploc
d-----       28/2/2025  8:26 a. m.                qps-plocm
d-----       28/2/2025  8:26 a. m.                quz-PE
d-----        1/4/2024  3:26 a. m.                ras
d-----        1/4/2024  3:26 a. m.                RasToast
d-----        1/4/2024  3:26 a. m.                Recovery
d-----        1/4/2024  3:26 a. m.                restore
d-----       28/2/2025  8:26 a. m.                ro-RO
d-----       28/2/2025  8:26 a. m.                ru-RU
d-----       11/7/2025  3:31 p. m.                setup
d-----        1/4/2024  3:26 a. m.                ShellExperiences
d-----       28/2/2025  8:26 a. m.                sk-SK
d-----       28/2/2025  8:26 a. m.                sl-SI
d-----       28/2/2025  8:19 a. m.                slmgr
d-----        1/4/2024  3:34 a. m.                SMI
d-----        1/4/2024  3:26 a. m.                Speech
d-----        1/4/2024  3:34 a. m.                Speech_OneCore
d-----        1/4/2024  3:26 a. m.                spp
d-----        1/4/2024  3:26 a. m.                sppui
d-----       28/2/2025  8:26 a. m.                sq-AL
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-BA
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-RS
d-----       28/2/2025  8:26 a. m.                sr-Latn-RS
d-----        1/4/2024  3:26 a. m.                sru
d-----       28/2/2025  8:26 a. m.                sv-SE
d-----       1/4/2024  12:27 p. m.                sysprep
d-----       28/2/2025  8:26 a. m.                ta-IN
d-----        1/4/2024  3:34 a. m.                Tasks
d-----       28/2/2025  8:26 a. m.                te-IN
d-----       28/2/2025  8:26 a. m.                th-TH
d-----       28/2/2025  8:26 a. m.                tr-TR
d-----       28/2/2025  8:26 a. m.                tt-RU
d-----       28/2/2025  8:26 a. m.                ug-CN
d-----       28/2/2025  8:26 a. m.                uk-UA
d-----       28/2/2025  8:26 a. m.                ur-PK
d-----       28/2/2025  8:26 a. m.                uz-Latn-UZ
d-----       28/2/2025  8:26 a. m.                vi-VN
d-----      30/8/2025  10:59 a. m.                wbem
d-----       28/2/2025  8:19 a. m.                WCN
d-----        1/4/2024  3:26 a. m.                WindowsPowerShell
d-----      30/8/2025  10:59 a. m.                WinMetadata
d-----       28/2/2025  8:19 a. m.                winrm
d-----       28/2/2025  8:26 a. m.                zh-CN
d-----       28/2/2025  8:26 a. m.                zh-TW
-a----        1/4/2024  3:22 a. m.           2151 12520437.cpx
-a----        1/4/2024  3:22 a. m.           2233 12520850.cpx
-a----      13/8/2025  10:55 a. m.          13208 3bc29097-7317-41d3-93b9-38a48f99d48a_mssrch.dll
-a----        1/4/2024  3:22 a. m.            232 @AppHelpToast.png
-a----        1/4/2024  3:22 a. m.            308 @AudioToastIcon.png
-a----        1/4/2024  3:22 a. m.            330 @EnrollmentToastIcon.png
-a----        1/4/2024  3:22 a. m.           1070 @VpnToastIcon.png
-a----        1/4/2024  3:22 a. m.            691 @WirelessDisplayToast.png
-a----      18/5/2025  10:58 a. m.         363008 aadauthhelper.dll
-a----      13/8/2025  10:55 a. m.        1259520 aadtb.dll
-a----      18/5/2025  10:57 a. m.         186296 aadWamExtension.dll
-a----      18/5/2025  10:57 a. m.         457216 AarSvc.dll
-a----      18/5/2025  10:57 a. m.         327680 AboveLockAppHost.dll
-a----      18/5/2025  10:57 a. m.         244224 accessibilitycpl.dll
-a----      31/3/2024  12:46 p. m.         213504 accountaccessor.dll
-a----      31/3/2024  12:44 p. m.         310784 AccountsRt.dll
-a----      13/8/2025  10:55 a. m.        2530944 AcGenral.dll
-a----      13/8/2025  10:55 a. m.         462336 AcLayers.dll
-a----        1/4/2024  3:22 a. m.           9216 acledit.dll
-a----      18/5/2025  10:57 a. m.         432640 aclui.dll
-a----      13/8/2025  10:55 a. m.         109568 acppage.dll
-a----      13/8/2025  10:55 a. m.         482816 AcSpecfc.dll
-a----       28/2/2025  8:24 a. m.         278528 ActionCenter.dll
-a----       28/2/2025  8:24 a. m.         108544 ActionCenterCPL.dll
-a----       28/2/2025  8:24 a. m.         136192 ActivationClient.dll
-a----      13/8/2025  10:55 a. m.         750080 ActivationManager.dll
-a----        1/4/2024  3:22 a. m.         228864 activeds.dll
-a----        1/4/2024  3:22 a. m.         112128 activeds.tlb
-a----       28/2/2025  8:24 a. m.        1417216 ActiveSyncProvider.dll
-a----      17/6/2025  10:26 a. m.         187904 actxprxy.dll
-a----        1/4/2024  3:22 a. m.          73728 AcWinRT.dll
-a----      17/6/2025  10:27 a. m.          38912 acwow64.dll
-a----       28/2/2025  8:24 a. m.          90112 AcXtrnal.dll
-a----        1/4/2024  3:22 a. m.          45056 AdaptiveCards.dll
-a----       28/2/2025  8:24 a. m.          54272 AddressParser.dll
-a----       14/3/2025  7:58 p. m.         436736 AdmTmpl.dll
-a----      18/5/2025  10:57 a. m.          71680 adprovider.dll
-a----       14/3/2025  7:57 p. m.         104448 adrclient.dll
-a----        1/4/2024  3:22 a. m.         201728 adsldp.dll
-a----       28/2/2025  8:24 a. m.         211968 adsldpc.dll
-a----        1/4/2024  3:22 a. m.          87040 adsmsext.dll
-a----        1/4/2024  3:22 a. m.         292864 adsnt.dll
-a----        8/7/2025  4:26 p. m.         940544 adtschema.dll
-a----        8/7/2025  4:26 p. m.         513960 advapi32.dll
-a----      17/6/2025  10:27 a. m.           2560 advapi32res.dll
-a----        1/4/2024  3:22 a. m.         124416 advpack.dll
-a----        1/4/2024  3:22 a. m.          30720 aeevts.dll
-a----      13/8/2025  10:55 a. m.         538224 aepic.dll
-a----      18/5/2025  10:57 a. m.         793088 agentactivationruntime.dll
-a----       28/2/2025  8:24 a. m.          13824 agentactivationruntimestarter.exe
-a----      18/5/2025  10:57 a. m.         837120 agentactivationruntimewindows.dll
-a----       31/3/2024  3:24 p. m.          18944 amcompat.tlb
-a----        1/4/2024  3:22 a. m.          72192 amsi.dll
-a----        1/4/2024  3:22 a. m.          82944 amstream.dll
-a----        1/4/2024  3:22 a. m.         212992 apds.dll
-a----      31/3/2024  12:47 p. m.          51712 APHostClient.dll
-a----      13/8/2025  10:55 a. m.         138240 ApiSetHost.AppExecutionAlias.dll
-a----      13/8/2025  10:55 a. m.         765552 AppContracts.dll
-a----       28/2/2025  8:23 a. m.         186368 AppExtension.dll
-a----      13/8/2025  10:55 a. m.         705072 apphelp.dll
-a----      18/5/2025  10:57 a. m.          30208 Apphlpdm.dll
-a----       28/2/2025  8:24 a. m.          57448 appidapi.dll
-a----       1/4/2024  12:30 p. m.         323584 AppIdPolicyEngineApi.dll
-a----       28/2/2025  8:24 a. m.          22016 appidtel.exe
-a----        1/4/2024  3:22 a. m.          45056 AppInstallerPrompt.Desktop.dll
-a----      13/8/2025  10:55 a. m.         291840 AppLockerCSP.dll
-a----       1/4/2024  12:30 p. m.         141312 AppManagementConfiguration.dll
-a----       1/4/2024  12:30 p. m.         162816 appmgmts.dll
-a----       1/4/2024  12:30 p. m.         378880 appmgr.dll
-a----      18/5/2025  10:58 a. m.         117760 AppointmentActivation.dll
-a----       28/2/2025  8:24 a. m.         602112 AppointmentApis.dll
-a----        8/7/2025  4:26 p. m.          11264 apprepapi.dll
-a----      13/8/2025  10:55 a. m.         614184 AppResolver.dll
-a----       28/2/2025  8:24 a. m.          27056 AppVClientPS.dll
-a----       28/2/2025  8:24 a. m.         144816 AppVDllSurrogate.exe
-a----        8/7/2025  4:26 p. m.        1282472 AppVEntSubsystems32.dll
-a----       28/2/2025  8:24 a. m.          15280 AppVSentinel.dll
-a----       28/2/2025  8:24 a. m.          19776 AppVTerminator.dll
-a----      13/8/2025  10:55 a. m.         534016 appwiz.cpl
-a----      13/8/2025  10:55 a. m.         353152 AppxAllUserStore.dll
-a----      18/5/2025  10:57 a. m.         215496 AppxApplicabilityEngine.dll
-a----      13/8/2025  10:55 a. m.        1145112 AppXDeploymentClient.dll
-a----      13/8/2025  10:55 a. m.        2167680 AppxPackaging.dll
-a----        1/4/2024  3:22 a. m.           3497 AppxProvisioning.xml
-a----      13/8/2025  10:55 a. m.         345600 AppxSip.dll
-a----      13/8/2025  10:54 a. m.        1237504 archiveint.dll
-a----       28/2/2025  8:24 a. m.          23040 ARP.EXE
-a----        1/4/2024  3:22 a. m.           2560 asferror.dll
-a----        1/4/2024  3:22 a. m.          23968 aspnet_counters.dll
-a----        1/4/2024  3:22 a. m.          54272 AssignedAccessRuntime.dll
-a----        1/4/2024  3:22 a. m.          77312 asycfilt.dll
-a----        1/4/2024  3:22 a. m.          25600 at.exe
-a----      18/5/2025  10:57 a. m.         103424 AtBroker.exe
-a----      18/5/2025  10:57 a. m.          84480 atl.dll
-a----        1/4/2024  3:22 a. m.          41984 atlthunk.dll
-a----      13/8/2025  10:55 a. m.          45568 atmlib.dll
-a----        1/4/2024  3:22 a. m.          19968 attrib.exe
-a----       1/4/2024  12:30 p. m.         247808 audiodev.dll
-a----      13/8/2025  10:55 a. m.        1836752 AudioEng.dll
-a----      13/8/2025  10:55 a. m.         414888 AUDIOKSE.dll
-a----      13/8/2025  10:55 a. m.        1541880 AudioSes.dll
-a----      17/6/2025  10:26 a. m.         127488 AuditNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          34304 auditpol.exe
-a----       28/2/2025  8:24 a. m.          64512 auditpolcore.dll
-a----      17/6/2025  10:26 a. m.          61440 AuditPolicyGPInterop.dll
-a----      17/6/2025  10:26 a. m.          95744 auditpolmsg.dll
-a----       28/2/2025  8:23 a. m.         158720 AuthBroker.dll
-a----      18/5/2025  10:58 a. m.         109568 AuthBrokerUI.dll
-a----      18/5/2025  10:57 a. m.          59392 AuthExt.dll
-a----        8/7/2025  4:26 p. m.         341504 authfwcfg.dll
-a----        1/4/2024  3:22 a. m.          28160 AuthFWGP.dll
-a----      13/8/2025  10:55 a. m.        5446656 AuthFWSnapin.dll
-a----        1/4/2024  3:22 a. m.         113152 AuthFWWizFwk.dll
-a----      13/8/2025  10:55 a. m.         223744 authui.dll
-a----      17/6/2025  10:27 a. m.         191488 authz.dll
-a----        1/4/2024  3:22 a. m.         966144 autochk.exe
-a----      13/8/2025  10:55 a. m.          58880 autofstx.exe
-a----        8/7/2025  4:26 p. m.          53248 AutomaticAppSignInPolicy.dll
-a----      18/5/2025  10:58 a. m.         151552 autopilot.dll
-a----       28/2/2025  8:24 a. m.         157696 autoplay.dll
-a----        1/4/2024  3:22 a. m.          73216 avicap32.dll
-a----        1/4/2024  3:22 a. m.         100864 avifil32.dll
-a----      17/6/2025  10:26 a. m.          30048 avrt.dll
-a----        1/4/2024  3:22 a. m.          41587 azman.msc
-a----       28/2/2025  8:24 a. m.         510464 azroles.dll
-a----        1/4/2024  3:22 a. m.         330240 azroleui.dll
-a----        1/4/2024  3:22 a. m.          26112 AzSqlExt.dll
-a----        1/4/2024  3:22 a. m.          62464 BackgroundMediaPolicy.dll
-a----        1/4/2024  3:22 a. m.          20288 backgroundTaskHost.exe
-a----        1/4/2024  3:22 a. m.          35328 BackgroundTransferHost.exe
-a----       28/2/2025  8:23 a. m.          13312 BamSettingsClient.dll
-a----       28/2/2025  8:24 a. m.         203696 basecsp.dll
-a----      13/8/2025  10:55 a. m.          85504 batmeter.dll
-a----        1/4/2024  3:22 a. m.          82944 bcastdvr.proxy.dll
-a----        1/4/2024  3:22 a. m.          89088 BcastDVRBroker.dll
-a----       28/2/2025  8:24 a. m.         381952 BcastDVRClient.dll
-a----       28/2/2025  8:24 a. m.         201728 BcastDVRCommon.dll
-a----      17/6/2025  10:26 a. m.         115760 bcd.dll
-a----      18/5/2025  10:57 a. m.         304840 BCP47Langs.dll
-a----      18/5/2025  10:57 a. m.         162304 BCP47mrm.dll
-a----      13/8/2025  10:55 a. m.         102312 bcrypt.dll
-a----      13/8/2025  10:55 a. m.         427200 bcryptprimitives.dll
-a----       28/2/2025  8:24 a. m.          88888 bdaplgin.ax
-a----      13/8/2025  10:55 a. m.         108032 bidispl.dll
-a----      13/8/2025  10:55 a. m.        6989824 BingMaps.dll
-a----       28/2/2025  8:24 a. m.         600064 BingOnlineServices.dll
-a----      13/8/2025  10:55 a. m.         343552 BioCredProv.dll
-a----      13/8/2025  10:55 a. m.         280064 BitLockerCsp.dll
-a----        1/4/2024  3:22 a. m.         191488 bitsadmin.exe
-a----       28/2/2025  8:24 a. m.          27648 bitsperf.dll
-a----       28/2/2025  8:24 a. m.          51200 BitsProxy.dll
-a----      13/8/2025  10:55 a. m.         320256 biwinrt.dll
-a----      13/8/2025  10:54 a. m.         182272 BluetoothApis.dll
-a----      17/6/2025  10:26 a. m.          84480 BluetoothOppPushClient.dll
-a----        1/4/2024  3:22 a. m.        3170304 boot.sdi
-a----        1/4/2024  3:22 a. m.          22984 bopomofo.uce
-a----        1/4/2024  3:22 a. m.          16384 BrokerFileDialog.dat
-a----        1/4/2024  3:22 a. m.         102400 BrokerFileDialog.dll
-a----        1/4/2024  3:22 a. m.          45056 browcli.dll
-a----        1/4/2024  3:22 a. m.          12288 browseui.dll
-a----      13/8/2025  10:55 a. m.         909824 BTAGService.dll
-a----      18/5/2025  10:57 a. m.         213504 bthprops.cpl
-a----      18/5/2025  10:57 a. m.         114688 BthRadioMedia.dll
-a----      13/8/2025  10:55 a. m.         151040 BthTelemetry.dll
-a----      17/6/2025  10:26 a. m.          38400 bthudtask.exe
-a----       28/2/2025  8:24 a. m.         125440 btpanui.dll
-a----        1/4/2024  3:22 a. m.          57856 BWContextHandler.dll
-a----       28/2/2025  8:23 a. m.          71168 ByteCodeGenerator.exe
-a----        8/7/2025  4:26 p. m.          87040 cabapi.dll
-a----        1/4/2024  3:22 a. m.         123928 cabinet.dll
-a----      13/8/2025  10:55 a. m.         176128 cabview.dll
-a----        1/4/2024  3:22 a. m.          28160 cacls.exe
-a----       28/2/2025  8:24 a. m.          26624 calc.exe
-a----      13/8/2025  10:55 a. m.          77312 CallButtons.dll
-a----      17/6/2025  10:26 a. m.          15360 CallButtons.ProxyStub.dll
-a----        1/4/2024  3:22 a. m.         146944 CallHistoryClient.dll
-a----        1/4/2024  3:22 a. m.          97280 CameraCaptureUI.dll
-a----       1/4/2024  12:30 p. m.          34120 CameraSettingsUIHost.exe
-a----        1/4/2024  3:22 a. m.          23184 camext.dll
-a----      13/8/2025  10:55 a. m.         344064 CapabilityAccessManagerClient.dll
-a----      17/6/2025  10:26 a. m.         306368 capauthz.dll
-a----      18/5/2025  10:57 a. m.          75776 capiprovider.dll
-a----        1/4/2024  3:22 a. m.          20992 capisp.dll
-a----       1/4/2024  12:30 p. m.          91648 CastingShellExt.dll
-a----        1/4/2024  3:22 a. m.         395776 catsrv.dll
-a----        1/4/2024  3:22 a. m.          24064 catsrvps.dll
-a----        1/4/2024  3:22 a. m.         419328 catsrvut.dll
-a----       28/2/2025  8:24 a. m.          72192 cca.dll
-a----        1/4/2024  3:22 a. m.         857088 cdosys.dll
-a----      13/8/2025  10:55 a. m.        5165568 cdp.dll
-a----      13/8/2025  10:55 a. m.        2422784 cdprt.dll
-a----        1/4/2024  3:22 a. m.         212992 cemapi.dll
-a----        1/4/2024  3:22 a. m.          33280 cero.rs
-a----      13/8/2025  10:55 a. m.         714752 certca.dll
-a----      13/8/2025  10:55 a. m.         397312 certcli.dll
-a----        8/7/2025  4:26 p. m.          39424 certCredProvider.dll
-a----       28/2/2025  8:24 a. m.          56320 certenc.dll
-a----      13/8/2025  10:55 a. m.        2461696 CertEnroll.dll
-a----      13/8/2025  10:55 a. m.          84992 CertEnrollCtrl.exe
-a----      13/8/2025  10:55 a. m.         338944 CertEnrollUI.dll
-a----        1/4/2024  3:22 a. m.          63081 certlm.msc
-a----        1/4/2024  3:22 a. m.        2009600 certmgr.dll
-a----        1/4/2024  3:22 a. m.          63070 certmgr.msc
-a----        1/4/2024  3:22 a. m.          57344 CertPKICmdlet.dll
-a----      18/5/2025  10:58 a. m.         146432 CertPolEng.dll
-a----      13/8/2025  10:55 a. m.         406528 certreq.exe
-a----      13/8/2025  10:55 a. m.        1307136 certutil.exe
-a----       1/4/2024  12:30 p. m.         241664 cewmdm.dll
-a----       28/2/2025  8:24 a. m.          67072 cfgbkend.dll
-a----      17/6/2025  10:26 a. m.         268656 cfgmgr32.dll
-a----        1/4/2024  3:22 a. m.          36272 cfmifs.dll
-a----        8/7/2025  4:26 p. m.          10240 cfmifsproxy.dll
-a----      13/8/2025  10:55 a. m.        5850112 Chakra.dll
-a----      18/5/2025  10:58 a. m.         131072 Chakradiag.dll
-a----       14/3/2025  7:58 p. m.         123392 Chakrathunk.dll
-a----      13/8/2025  10:55 a. m.         257536 charmap.exe
-a----        1/4/2024  3:22 a. m.         110592 chartv.dll
-a----       28/2/2025  8:24 a. m.         531968 ChatApis.dll
-a----        1/4/2024  3:22 a. m.          12800 chcp.com
-a----       28/2/2025  8:24 a. m.          36352 CheckNetIsolation.exe
-a----        1/4/2024  3:22 a. m.          23552 chkdsk.exe
-a----        1/4/2024  3:22 a. m.          19968 chkntfs.exe
-a----        1/4/2024  3:22 a. m.          28672 choice.exe
-a----        1/4/2024  3:22 a. m.         167640 chs_singlechar_pinyin.dat
-a----        1/4/2024  3:22 a. m.          11264 CHxReadingStringIME.dll
-a----        8/7/2025  4:26 p. m.         164352 cic.dll
-a----        1/4/2024  3:22 a. m.          42496 cipher.exe
-a----       1/4/2024  12:30 p. m.          33280 CIWmi.dll
-a----        1/4/2024  3:22 a. m.         519504 clbcatq.dll
-a----        8/7/2025  4:26 p. m.         145920 cldapi.dll
-a----        8/7/2025  4:26 p. m.         265728 cleanmgr.exe
-a----      13/8/2025  10:55 a. m.          72704 clfsw32.dll
-a----        1/4/2024  3:22 a. m.          80896 cliconfg.dll
-a----        1/4/2024  3:22 a. m.          29184 cliconfg.exe
-a----        1/4/2024  3:22 a. m.          37376 cliconfg.rll
-a----        1/4/2024  3:22 a. m.          25600 clip.exe
-a----      18/5/2025  10:58 a. m.         169984 ClipboardServer.dll
-a----       28/2/2025  8:24 a. m.         196912 Clipc.dll
-a----      13/8/2025  10:55 a. m.        1236896 CloudExperienceHostCommon.dll
-a----      18/5/2025  10:57 a. m.         212384 CloudExperienceHostUser.dll
-a----      18/5/2025  10:57 a. m.          72368 CloudNotifications.exe
-a----        1/4/2024  3:22 a. m.          14336 clrhost.dll
-a----      13/8/2025  10:55 a. m.        1034752 clusapi.dll
-a----        1/4/2024  3:22 a. m.          33792 cmcfg32.dll
-a----      13/8/2025  10:55 a. m.         286208 cmd.exe
-a----      18/5/2025  10:57 a. m.          34304 cmdext.dll
-a----        1/4/2024  3:22 a. m.         495616 cmdial32.dll
-a----        1/4/2024  3:22 a. m.          17920 cmdkey.exe
-a----        1/4/2024  3:22 a. m.          47616 cmdl32.exe
-a----      17/6/2025  10:26 a. m.          24576 cmgrcspps.dll
-a----        8/7/2025  4:26 p. m.         193936 cmifw.dll
-a----       28/2/2025  8:24 a. m.          31232 cmintegrator.dll
-a----        1/4/2024  3:22 a. m.          33792 cmlua.dll
-a----      13/8/2025  10:55 a. m.          90624 cmmon32.exe
-a----        1/4/2024  3:22 a. m.          24576 cmpbk32.dll
-a----        1/4/2024  3:22 a. m.          89600 cmstp.exe
-a----        1/4/2024  3:22 a. m.          16384 cmstplua.dll
-a----        1/4/2024  3:22 a. m.          46592 cmutil.dll
-a----        1/4/2024  3:22 a. m.         105472 cngcredui.dll
-a----      18/5/2025  10:57 a. m.          78848 cngprovider.dll
-a----        1/4/2024  3:22 a. m.          35840 cnvfat.dll
-a----        1/4/2024  3:22 a. m.          27648 cob-au.rs
-a----        1/4/2024  3:22 a. m.          70144 colbact.dll
-a----        8/7/2025  4:26 p. m.         206144 COLORCNV.DLL
-a----       28/2/2025  8:24 a. m.          86528 colorcpl.exe
-a----      13/8/2025  10:55 a. m.         136192 colorui.dll
-a----      13/8/2025  10:55 a. m.        2675976 combase.dll
-a----        1/4/2024  3:22 a. m.           8704 comcat.dll
-a----        8/7/2025  4:26 p. m.         584576 comctl32.dll
-a----      13/8/2025  10:55 a. m.         738304 comdlg32.dll
-a----        1/4/2024  3:22 a. m.         124118 comexp.msc
-a----      18/5/2025  10:57 a. m.         388040 coml2.dll
-a----        1/4/2024  3:22 a. m.          24064 comp.exe
-a----        1/4/2024  3:22 a. m.          43008 compact.exe
-a----        1/4/2024  3:22 a. m.         113256 compmgmt.msc
-a----        1/4/2024  3:22 a. m.           8960 compobj.dll
-a----      18/5/2025  10:57 a. m.         104960 ComposableShellProxyStub.dll
-a----      13/8/2025  10:55 a. m.         192184 CompPkgSup.dll
-a----       28/2/2025  8:24 a. m.         101376 compstui.dll
-a----        1/4/2024  3:22 a. m.          47616 ComputerDefaults.exe
-a----       28/2/2025  8:24 a. m.         117760 comrepl.dll
-a----      17/6/2025  10:26 a. m.           2560 comres.dll
-a----        1/4/2024  3:22 a. m.         233984 comsnap.dll
-a----       28/2/2025  8:24 a. m.        1364480 comsvcs.dll
-a----        1/4/2024  3:22 a. m.         631808 comuid.dll
-a----       11/6/2025  5:25 a. m.         259688 concrt140.dll
-a----      20/10/2024  3:58 p. m.         570936 concrt140d.dll
-a----      18/5/2025  10:57 a. m.          69632 ConfigureExpandedStorage.dll
-a----        1/4/2024  3:22 a. m.         256512 connect.dll
-a----        1/4/2024  3:22 a. m.          41984 ConnectedAccountState.dll
-a----       28/2/2025  8:24 a. m.         143872 console.dll
-a----      13/8/2025  10:55 a. m.         299520 ConsoleLogon.dll
-a----        8/7/2025  4:26 p. m.          81920 ContactActivation.dll
-a----       28/2/2025  8:24 a. m.         784896 ContactApis.dll
-a----      13/8/2025  10:55 a. m.         246272 container.dll
-a----      13/8/2025  10:55 a. m.        1397632 ContentDeliveryManager.Utilities.dll
-a----      17/6/2025  10:26 a. m.          99840 control.exe
-a----        1/4/2024  6:54 p. m.         275448 ControlLib32.dll
-a----        1/4/2024  3:22 a. m.          18944 convert.exe
-ar---      18/5/2025  10:58 a. m.         175168 coreglobconfig.dll
-a----      18/5/2025  10:57 a. m.         263680 CoreMas.dll
-a----      17/6/2025  10:26 a. m.         894120 CoreMessaging.dll
-a----       1/4/2024  12:30 p. m.          19968 CoreMmRes.dll
-a----       28/2/2025  8:24 a. m.         155064 CorePrivacySettingsStore.dll
-a----      17/6/2025  10:26 a. m.         466944 CoreShellAPI.dll
-a----      13/8/2025  10:55 a. m.        2708088 CoreUIComponents.dll
-a----        8/7/2025  4:26 p. m.          72704 correngine.dll
-a----      13/8/2025  10:55 a. m.         428544 CPFilters.dll
-a----        8/7/2025  4:26 p. m.         163240 CredentialUIBroker.exe
-a----        1/4/2024  3:22 a. m.          88576 CredProv2faHelper.dll
-a----      17/6/2025  10:26 a. m.          51712 CredProvCommonCore.dll
-a----        8/7/2025  4:26 p. m.         525824 CredProvDataModel.dll
-a----      13/8/2025  10:55 a. m.         105472 CredProvHelper.dll
-a----      13/8/2025  10:55 a. m.         349184 credprovhost.dll
-a----      13/8/2025  10:55 a. m.         327680 credprovs.dll
-a----      13/8/2025  10:55 a. m.         161792 credprovslegacy.dll
-a----        8/7/2025  4:26 p. m.          20480 credssp.dll
-a----      18/5/2025  10:57 a. m.          66560 credui.dll
-a----       14/3/2025  7:57 p. m.          31744 credwiz.exe
-a----        1/4/2024  3:22 a. m.         149019 crtdll.dll
-a----      13/8/2025  10:55 a. m.        1066600 crypt32.dll
-a----      13/8/2025  10:55 a. m.          33160 cryptbase.dll
-a----       28/2/2025  8:24 a. m.          26624 cryptdlg.dll
-a----        1/4/2024  3:22 a. m.          59904 cryptdll.dll
-a----        1/4/2024  3:22 a. m.          60416 cryptext.dll
-a----      18/5/2025  10:57 a. m.         170008 cryptnet.dll
-a----      13/8/2025  10:55 a. m.         389632 cryptngc.dll
-a----      18/5/2025  10:57 a. m.        1639400 cryptoss.dll
-a----        1/4/2024  3:22 a. m.         256512 CryptoWinRT.dll
-a----      13/8/2025  10:55 a. m.          77032 cryptsp.dll
-a----        1/4/2024  3:22 a. m.          53248 crypttpmeksvc.dll
-a----      18/5/2025  10:57 a. m.         296960 cryptui.dll
-a----        1/4/2024  3:22 a. m.         107008 cryptuiwizard.dll
-a----       28/2/2025  8:23 a. m.         101712 cryptxml.dll
-a----        1/4/2024  3:22 a. m.          41472 cscapi.dll
-a----        1/4/2024  3:22 a. m.          23040 cscdll.dll
-a----      18/5/2025  10:58 a. m.         197632 cscobj.dll
-a----      13/8/2025  10:55 a. m.         176640 cscript.exe
-a----        1/4/2024  3:22 a. m.          40448 csrr.rs
-a----        8/7/2025  4:26 p. m.          73956 ctac.json
-a----      18/5/2025  10:58 a. m.          38400 ctfmon.exe
-a----        1/4/2024  3:22 a. m.          27136 ctl3d32.dll
-a----        1/4/2024  3:22 a. m.          75264 cttune.exe
-a----        1/4/2024  3:22 a. m.          35840 cttunesvr.exe
-a----      13/8/2025  10:54 a. m.         633432 curl.exe
-a----        1/4/2024  3:22 a. m.         225792 C_G18030.DLL
-a----        1/4/2024  3:22 a. m.          12800 c_GSM7.DLL
-a----        1/4/2024  3:22 a. m.          14848 C_IS2022.DLL
-a----        1/4/2024  3:22 a. m.          12800 C_ISCII.DLL
-a----      13/8/2025  10:55 a. m.        5387104 d2d1.dll
-a----        1/4/2024  3:22 a. m.        1063424 d3d10.dll
-a----       28/2/2025  8:24 a. m.          34816 d3d10core.dll
-a----      18/5/2025  10:57 a. m.         339936 d3d10level9.dll
-a----      13/8/2025  10:55 a. m.        7089592 d3d10warp.dll
-a----       28/2/2025  8:24 a. m.         156672 d3d10_1.dll
-a----       28/2/2025  8:24 a. m.          35840 d3d10_1core.dll
-a----      13/8/2025  10:55 a. m.        2058320 d3d11.dll
-a----        8/7/2025  4:26 p. m.         461312 d3d11on12.dll
-a----      18/5/2025  10:57 a. m.         101288 D3D12.dll
-a----      13/8/2025  10:55 a. m.        2161120 D3D12Core.dll
-a----      13/8/2025  10:55 a. m.         740864 d3d8.dll
-a----        8/7/2025  4:26 p. m.          13312 d3d8thk.dll
-a----      13/8/2025  10:55 a. m.        1567112 d3d9.dll
-a----      13/8/2025  10:55 a. m.         611840 d3d9on12.dll
-a----       12/3/2007  4:42 p. m.        1123696 D3DCompiler_33.dll
-a----       16/5/2007  4:45 p. m.        1124720 D3DCompiler_34.dll
-a----       19/7/2007  6:14 p. m.        1358192 D3DCompiler_35.dll
-a----      12/10/2007  3:14 p. m.        1374232 D3DCompiler_36.dll
-a----        5/3/2008  3:56 p. m.        1420824 D3DCompiler_37.dll
-a----       30/5/2008  2:11 p. m.        1491992 D3DCompiler_38.dll
-a----      10/7/2008  11:00 a. m.        1493528 D3DCompiler_39.dll
-a----      15/10/2008  6:22 a. m.        2036576 D3DCompiler_40.dll
-a----        9/3/2009  3:27 p. m.        1846632 D3DCompiler_41.dll
-a----        4/9/2009  5:29 p. m.        1974616 D3DCompiler_42.dll
-a----      26/5/2010  11:41 a. m.        2106216 D3DCompiler_43.dll
-a----        8/7/2025  4:26 p. m.        4091904 D3DCompiler_47.dll
-a----        4/9/2009  5:29 p. m.        5501792 d3dcsx_42.dll
-a----      26/5/2010  11:41 a. m.        1868128 d3dcsx_43.dll
-a----      17/6/2025  10:26 a. m.         329728 d3dim.dll
-a----      17/6/2025  10:26 a. m.         404992 d3dim700.dll
-a----      17/6/2025  10:26 a. m.         596480 d3dramp.dll
-a----      18/5/2025  10:57 a. m.         128704 D3DSCache.dll
-a----      29/11/2006  1:06 p. m.         440080 d3dx10.dll
-a----       15/3/2007  4:57 p. m.         443752 d3dx10_33.dll
-a----       16/5/2007  4:45 p. m.         443752 d3dx10_34.dll
-a----       19/7/2007  6:14 p. m.         444776 d3dx10_35.dll
-a----       2/10/2007  9:56 a. m.         444776 d3dx10_36.dll
-a----       5/2/2008  11:07 p. m.         462864 d3dx10_37.dll
-a----       30/5/2008  2:11 p. m.         467984 d3dx10_38.dll
-a----      10/7/2008  11:01 a. m.         467984 d3dx10_39.dll
-a----      15/10/2008  6:22 a. m.         452440 d3dx10_40.dll
-a----        9/3/2009  3:27 p. m.         453456 d3dx10_41.dll
-a----        4/9/2009  5:29 p. m.         453456 d3dx10_42.dll
-a----      26/5/2010  11:41 a. m.         470880 d3dx10_43.dll
-a----        4/9/2009  5:29 p. m.         235344 d3dx11_42.dll
-a----      26/5/2010  11:41 a. m.         248672 d3dx11_43.dll
-a----        5/2/2005  7:45 p. m.        2222800 d3dx9_24.dll
-a----       18/3/2005  5:19 p. m.        2337488 d3dx9_25.dll
-a----       26/5/2005  3:34 p. m.        2297552 d3dx9_26.dll
-a----       22/7/2005  7:59 p. m.        2319568 d3dx9_27.dll
-a----       5/12/2005  6:09 p. m.        2323664 d3dx9_28.dll
-a----        3/2/2006  8:43 a. m.        2332368 d3dx9_29.dll
-a----      31/3/2006  12:40 p. m.        2388176 d3dx9_30.dll
-a----       28/9/2006  4:05 p. m.        2414360 d3dx9_31.dll
-a----      29/11/2006  1:06 p. m.        3426072 d3dx9_32.dll
-a----       12/3/2007  4:42 p. m.        3495784 d3dx9_33.dll
-a----       16/5/2007  4:45 p. m.        3497832 d3dx9_34.dll
-a----       19/7/2007  6:14 p. m.        3727720 d3dx9_35.dll
-a----      12/10/2007  3:14 p. m.        3734536 d3dx9_36.dll
-a----        5/3/2008  3:56 p. m.        3786760 D3DX9_37.dll
-a----       30/5/2008  2:11 p. m.        3850760 D3DX9_38.dll
-a----      10/7/2008  11:00 a. m.        3851784 D3DX9_39.dll
-a----      15/10/2008  6:22 a. m.        4379984 D3DX9_40.dll
-a----        9/3/2009  3:27 p. m.        4178264 D3DX9_41.dll
-a----        4/9/2009  5:29 p. m.        1892184 D3DX9_42.dll
-a----      26/5/2010  11:41 a. m.        1998168 D3DX9_43.dll
-a----        1/4/2024  3:22 a. m.          58880 d3dxof.dll
-a----        1/4/2024  3:22 a. m.           9216 dabapi.dll
-a----       14/3/2025  7:58 p. m.         273408 DaOtpCredentialProvider.dll
-a----        1/4/2024  3:22 a. m.          62464 dataclen.dll
-a----      17/6/2025  10:26 a. m.         293376 DataExchange.dll
-a----        1/4/2024  3:22 a. m.          81408 davclnt.dll
-a----        1/4/2024  3:22 a. m.          22528 davhlpr.dll
-a----       28/2/2025  8:24 a. m.         329728 DavSyncProvider.dll
-a----      13/8/2025  10:55 a. m.         876032 daxexec.dll
-a----      13/8/2025  10:55 a. m.         206336 dbgcore.dll
-a----        1/4/2024  3:22 a. m.        6097408 dbgeng.dll
-a----      17/6/2025  10:26 a. m.        1851808 dbghelp.dll
-a----        1/4/2024  3:22 a. m.         720896 DbgModel.dll
-a----        1/4/2024  3:22 a. m.         109568 dbnetlib.dll
-a----        1/4/2024  3:22 a. m.          19968 dbnmpntw.dll
-a----      18/5/2025  10:57 a. m.         105472 dccw.exe
-a----       28/2/2025  8:24 a. m.          12288 dciman32.dll
-a----        1/4/2024  3:22 a. m.          10752 dcomcnfg.exe
-a----      13/8/2025  10:55 a. m.        1671984 dcomp.dll
-a----        1/4/2024  3:22 a. m.          27056 DDACLSys.dll
-a----      13/8/2025  10:55 a. m.         321536 ddisplay.dll
-a----        1/4/2024  3:22 a. m.          41472 ddodiag.exe
-a----        1/4/2024  3:22 a. m.          11776 DDOIProxy.dll
-a----        1/4/2024  3:22 a. m.          42824 DDORes.dll
-a----      13/8/2025  10:55 a. m.         541696 ddraw.dll
-a----        8/7/2025  4:26 p. m.          43008 ddrawex.dll
-a----        1/4/2024  3:22 a. m.           4802 DefaultAccountTile.png
-a----        1/4/2024  3:22 a. m.          20240 DefaultDeviceManager.dll
-a----        1/4/2024  3:22 a. m.          22016 DefaultPrinterProvider.dll
-a----        1/4/2024  3:22 a. m.          25600 delegatorprovider.dll
-a----      18/5/2025  10:57 a. m.         202752 desk.cpl
-a----        1/4/2024  3:22 a. m.          41984 DesktopShellAppStateContract.dll
-a----        1/4/2024  3:22 a. m.         103392 DevDispItemProvider.dll
-a----       28/2/2025  8:24 a. m.         102416 devenum.dll
-a----      18/5/2025  10:57 a. m.         211832 deviceaccess.dll
-a----      18/5/2025  10:58 a. m.          79072 deviceassociation.dll
-a----      13/8/2025  10:55 a. m.         223232 DeviceCenter.dll
-a----      18/5/2025  10:58 a. m.          56320 DeviceCredential.dll
-a----        1/4/2024  3:22 a. m.          31232 DeviceDisplayStatusManager.dll
-a----      13/8/2025  10:55 a. m.        2534400 DeviceFlows.DataModel.dll
-a----      13/8/2025  10:55 a. m.         226304 devicengccredprov.dll
-a----       28/2/2025  8:24 a. m.         260096 DevicePairing.dll
-a----      17/6/2025  10:26 a. m.          93184 DevicePairingFolder.dll
-a----      18/5/2025  10:56 a. m.          21504 DevicePairingProxy.dll
-a----        1/4/2024  3:22 a. m.          90624 DevicePairingWizard.exe
-a----       28/2/2025  8:24 a. m.          76720 DeviceReactivation.dll
-a----      13/8/2025  10:55 a. m.          91136 DeviceSetupStatusProvider.dll
-a----        1/4/2024  3:22 a. m.          12800 DeviceUxRes.dll
-a----        1/4/2024  3:22 a. m.         145622 devmgmt.msc
-a----        8/7/2025  4:26 p. m.         863232 devmgr.dll
-a----        1/4/2024  3:22 a. m.         143032 devobj.dll
-a----       28/2/2025  8:24 a. m.          58368 devrtl.dll
-a----       14/3/2025  7:57 p. m.         102912 dfrgui.exe
-a----        1/4/2024  3:22 a. m.          45568 dfscli.dll
-a----       28/2/2025  8:24 a. m.        1205248 dfshim.dll
-a----        1/4/2024  3:22 a. m.          65536 DfsShlEx.dll
-a----      13/8/2025  10:55 a. m.          31632 dhcpcmonitor.dll
-a----      13/8/2025  10:55 a. m.         368016 dhcpcore.dll
-a----      13/8/2025  10:55 a. m.         257408 dhcpcore6.dll
-a----      13/8/2025  10:55 a. m.         103296 dhcpcsvc.dll
-a----      13/8/2025  10:55 a. m.          88448 dhcpcsvc6.dll
-a----        1/4/2024  3:22 a. m.         143360 dhcpsapi.dll
-a----       28/2/2025  8:24 a. m.          54272 diagnosticdataquery.dll
-a----      13/8/2025  10:55 a. m.          38824 DiagnosticDataSettings.dll
-a----        1/4/2024  3:22 a. m.          91648 DiagnosticInvoker.dll
-a----       28/2/2025  8:24 a. m.         169472 dialclient.dll
-a----      17/6/2025  10:27 a. m.          33280 dialer.exe
-a----       28/2/2025  8:24 a. m.          45056 DialogBlockerProc.dll
-a----      18/5/2025  10:57 a. m.         363520 DictationManager.dll
-a----      18/5/2025  10:57 a. m.         356864 difxapi.dll
-a----      13/8/2025  10:55 a. m.          90624 dimsjob.dll
-a----      18/5/2025  10:57 a. m.          62976 dimsroam.dll
-a----       28/2/2025  8:24 a. m.         141824 dinput.dll
-a----       28/2/2025  8:24 a. m.         176640 dinput8.dll
-a----        1/4/2024  3:22 a. m.          20992 Direct2DDesktop.dll
-a----      13/8/2025  10:55 a. m.         517096 directmanipulation.dll
-a----        1/4/2024  3:22 a. m.        5132720 directml.dll
-a----       14/3/2025  7:57 p. m.         107984 directsr.dll
-a----      13/8/2025  10:55 a. m.         344048 directxdatabasehelper.dll
-a----        1/4/2024  3:22 a. m.          47682 diskmgmt.msc
-a----        1/4/2024  3:22 a. m.         153600 diskpart.exe
-a----        1/4/2024  3:22 a. m.          22016 diskperf.exe
-a----        1/4/2024  3:22 a. m.          47616 diskusage.exe
-a----        1/4/2024  3:22 a. m.         237984 Dism.exe
-a----      13/8/2025  10:55 a. m.         934272 DismApi.dll
-a----      13/8/2025  10:55 a. m.         456192 DispBroker.dll
-a----       28/2/2025  8:24 a. m.          15360 dispex.dll
-a----        1/4/2024  3:22 a. m.         141312 Display.dll
-a----       14/3/2025  7:57 p. m.         112128 DisplayManager.dll
-a----        1/4/2024  3:22 a. m.          14336 djctq.rs
-a----        1/4/2024  3:22 a. m.          20800 dllhost.exe
-a----        1/4/2024  3:22 a. m.          11264 dllhst3g.exe
-a----        8/7/2025  4:26 p. m.         286720 dlnashext.dll
-a----       14/3/2025  7:57 p. m.           6656 DMAlertListener.ProxyStub.dll
-a----       14/3/2025  7:57 p. m.          55296 DmApiSetExtImplDesktop.dll
-a----      17/6/2025  10:26 a. m.           2560 DMAppsRes.dll
-a----      18/5/2025  10:57 a. m.          59392 dmband.dll
-a----       14/3/2025  7:57 p. m.         114688 dmcfgutils.dll
-a----      13/8/2025  10:55 a. m.         440112 dmcmnutils.dll
-a----        1/4/2024  3:22 a. m.          11776 dmcommandlineutils.dll
-a----       28/2/2025  8:24 a. m.          76800 dmcompos.dll
-a----      17/6/2025  10:26 a. m.         303616 dmdlgs.dll
-a----        1/4/2024  3:22 a. m.         216576 dmdskmgr.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres2.dll
-a----      13/8/2025  10:55 a. m.         894976 dmenrollengine.dll
-a----      18/5/2025  10:57 a. m.         233984 dmime.dll
-a----      17/6/2025  10:26 a. m.          22016 dmintf.dll
-a----        1/4/2024  3:22 a. m.          12288 dmiso8601utils.dll
-a----      17/6/2025  10:26 a. m.          66048 dmloader.dll
-a----       28/2/2025  8:24 a. m.          45568 dmocx.dll
-a----        1/4/2024  3:22 a. m.          24064 dmoleaututils.dll
-a----        1/4/2024  3:22 a. m.          34816 dmprocessxmlfiltered.dll
-a----       14/3/2025  7:57 p. m.          21504 dmpushproxy.dll
-a----       14/3/2025  7:57 p. m.        2986456 DMRCDecoder.dll
-a----      18/5/2025  10:57 a. m.         120832 dmscript.dll
-a----       28/2/2025  8:24 a. m.         123904 dmstyle.dll
-a----       28/2/2025  8:24 a. m.         117248 dmsynth.dll
-a----      17/6/2025  10:26 a. m.         148480 dmusic.dll
-a----      17/6/2025  10:26 a. m.          22016 dmutil.dll
-a----        1/4/2024  3:22 a. m.         159232 dmvdsitf.dll
-a----       28/2/2025  8:24 a. m.         115200 dmview.ocx
-a----      18/5/2025  10:57 a. m.         111104 dmxmlhelputils.dll
-a----      13/8/2025  10:55 a. m.         901832 dnsapi.dll
-a----      13/8/2025  10:55 a. m.         139672 dnscmmc.dll
-a----        1/4/2024  3:22 a. m.          36352 docprop.dll
-a----      13/8/2025  10:55 a. m.        1016024 DolbyDecMFT.dll
-a----      17/6/2025  10:26 a. m.          38264 DolbyDecMFT_redirect.dll
-a----        1/4/2024  3:22 a. m.          16896 doskey.exe
-a----      17/6/2025  10:26 a. m.         138240 dot3api.dll
-a----        1/4/2024  3:22 a. m.          56832 dot3cfg.dll
-a----      18/5/2025  10:57 a. m.          80896 dot3gpclnt.dll
-a----      13/8/2025  10:55 a. m.         300544 dot3gpui.dll
-a----       28/2/2025  8:24 a. m.          85504 dot3msm.dll
-a----        1/4/2024  3:22 a. m.         294912 dot3ui.dll
-a----        1/4/2024  3:22 a. m.          13824 dpapi.dll
-a----        1/4/2024  3:22 a. m.          73728 dpapimig.exe
-a----      18/5/2025  10:57 a. m.          70656 dpapiprovider.dll
-a----        1/4/2024  3:22 a. m.          77824 DpiScaling.exe
-a----       17/6/2025  3:46 p. m.          23040 dplaysvr.exe
-a----       17/6/2025  3:47 p. m.         226816 dplayx.dll
-a----       17/6/2025  3:47 p. m.          27136 dpmodemx.dll
-a----       17/6/2025  3:46 p. m.           5120 dpnaddr.dll
-a----       17/6/2025  3:47 p. m.          63488 dpnathlp.dll
-a----       17/6/2025  3:47 p. m.         401408 dpnet.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhpast.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhupnp.dll
-a----       17/6/2025  3:47 p. m.           5120 dpnlobby.dll
-a----       17/6/2025  3:47 p. m.          23040 dpnsvr.exe
-a----       17/6/2025  3:47 p. m.          48640 dpwsockx.dll
-a----        8/7/2025  4:26 p. m.         861072 dpx.dll
-a----        1/4/2024  3:22 a. m.          42496 DragDropExperienceDataExchangeDelegated.dll
-a----      17/6/2025  10:26 a. m.          68608 driverquery.exe
-a----        1/4/2024  3:22 a. m.          22016 drprov.dll
-a----      13/8/2025  10:55 a. m.         198656 drvsetup.dll
-a----      13/8/2025  10:55 a. m.        1215888 drvstore.dll
-a----       28/2/2025  8:24 a. m.          40448 dsauth.dll
-a----        1/4/2024  3:22 a. m.         144384 DscCoreConfProv.dll
-a----       28/2/2025  8:23 a. m.          42928 dsclient.dll
-a----      18/5/2025  10:57 a. m.         157184 dsdmo.dll
-a----        1/4/2024  3:22 a. m.         110080 dskquota.dll
-a----        1/4/2024  3:22 a. m.         199168 dskquoui.dll
-a----      17/6/2025  10:26 a. m.         458752 dsound.dll
-a----        1/4/2024  3:22 a. m.          23552 dsparse.dll
-a----        1/4/2024  3:22 a. m.         153088 dsprop.dll
-a----       28/2/2025  8:23 a. m.         154112 dsquery.dll
-a----      13/8/2025  10:55 a. m.        1270640 dsreg.dll
-a----        1/4/2024  3:22 a. m.          26328 dsrole.dll
-a----        1/4/2024  3:24 a. m.         215943 dssec.dat
-a----        1/4/2024  3:22 a. m.          49664 dssec.dll
-a----      17/6/2025  10:26 a. m.         138992 dssenh.dll
-a----        1/4/2024  3:22 a. m.         136192 Dsui.dll
-a----        1/4/2024  3:22 a. m.          73728 dsuiext.dll
-a----      17/6/2025  10:26 a. m.          48128 dswave.dll
-a----      18/5/2025  10:58 a. m.         105472 dtdump.exe
-a----      17/6/2025  10:26 a. m.          77312 dtsh.dll
-a----      17/6/2025  10:26 a. m.        1474560 dui70.dll
-a----      13/8/2025  10:55 a. m.         544768 duser.dll
-a----        1/4/2024  3:22 a. m.          42496 dusmapi.dll
-a----        1/4/2024  3:22 a. m.          12800 dvdplay.exe
-a----      13/8/2025  10:55 a. m.         152456 dwmapi.dll
-a----        8/7/2025  4:26 p. m.        2143744 DWrite.dll
-a----      18/5/2025  10:57 a. m.         206848 DWWIN.EXE
-a----      13/8/2025  10:55 a. m.         235648 DXCore.dll
-a----      13/8/2025  10:55 a. m.         307200 dxdiag.exe
-a----      13/8/2025  10:55 a. m.         432640 dxdiagn.dll
-a----      13/8/2025  10:55 a. m.        1061528 dxgi.dll
-a----        1/4/2024  3:22 a. m.        1155504 dxilconv.dll
-a----      17/6/2025  10:26 a. m.           5632 dxmasf.dll
-a----        1/4/2024  3:22 a. m.         256000 DxpTaskSync.dll
-a----        1/4/2024  3:22 a. m.         403968 dxtmsft.dll
-a----        1/4/2024  3:22 a. m.         268800 dxtrans.dll
-a----      17/6/2025  10:26 a. m.         134392 dxva2.dll
-a----        8/7/2025  4:26 p. m.         270336 eapp3hst.dll
-a----      18/5/2025  10:57 a. m.         217088 eappcfg.dll
-a----       28/2/2025  8:24 a. m.          87552 eappgnui.dll
-a----      13/8/2025  10:55 a. m.         307712 eapphost.dll
-a----       28/2/2025  8:24 a. m.          67584 eappprxy.dll
-a----        8/7/2025  4:26 p. m.          81920 eapprovp.dll
-a----      13/8/2025  10:55 a. m.         224768 eapputil.dll
-a----        8/7/2025  4:26 p. m.         132608 eapsimextdesktop.dll
-a----        8/7/2025  4:26 p. m.         127488 EapTeapConfig.dll
-a----        1/4/2024  3:22 a. m.          85504 EapTeapExt.dll
-a----      13/8/2025  10:55 a. m.         283136 EaseOfAccessDialog.exe
-a----      13/8/2025  10:55 a. m.         147456 easwrt.dll
-a----      13/8/2025  10:55 a. m.       20147712 edgehtml.dll
-a----      13/8/2025  10:55 a. m.         373248 edgeIso.dll
-a----       14/3/2025  7:58 p. m.         728576 EdgeManager.dll
-a----        8/7/2025  4:26 p. m.          92672 EditBufferTestHook.dll
-a----       28/2/2025  8:24 a. m.         219624 EditionUpgradeHelper.dll
-a----      18/5/2025  10:58 a. m.         254176 EditionUpgradeManagerObj.dll
-a----       28/2/2025  8:23 a. m.         117248 edpauditapi.dll
-a----       28/2/2025  8:23 a. m.          56320 edpnotify.exe
-a----       28/2/2025  8:23 a. m.         103424 edputil.dll
-a----       28/2/2025  8:23 a. m.         109056 efsadu.dll
-a----        8/7/2025  4:26 p. m.          74752 efsext.dll
-a----        1/4/2024  3:22 a. m.          12800 efsui.exe
-a----        1/4/2024  3:22 a. m.         107520 efsutil.dll
-a----        8/7/2025  4:26 p. m.         593920 efswrt.dll
-a----       28/2/2025  8:24 a. m.         119296 EhStorAPI.dll
-a----        1/4/2024  3:22 a. m.         121344 EhStorAuthn.exe
-a----        1/4/2024  3:22 a. m.         108032 EhStorPwdMgr.dll
-a----        1/4/2024  3:22 a. m.         185344 els.dll
-a----       28/2/2025  8:24 a. m.          62976 ELSCore.dll
-a----        1/4/2024  3:22 a. m.         122368 elshyph.dll
-a----       14/3/2025  7:58 p. m.         593920 elslad.dll
-a----       28/2/2025  8:24 a. m.          25088 elsTrans.dll
-a----       28/2/2025  8:24 a. m.         758272 EmailApis.dll
-a----        1/4/2024  3:22 a. m.          43520 embeddedmodesvcapi.dll
-a----        1/4/2024  3:22 a. m.          27136 encapi.dll
-a----      18/5/2025  10:57 a. m.          44544 enrollmentapi.dll
-a----        1/4/2024  3:22 a. m.          13312 EnterpriseAppMgmtClient.dll
-a----      18/5/2025  10:57 a. m.          90112 enterpriseresourcemanager.dll
-a----        1/4/2024  3:22 a. m.          72192 eqossnap.dll
-a----        1/4/2024  3:22 a. m.         148992 ErrorDetails.dll
-a----        1/4/2024  3:22 a. m.          41472 ErrorDetailsCore.dll
-a----      18/5/2025  10:57 a. m.         352256 es.dll
-a----      18/5/2025  10:57 a. m.          40448 EsdSip.dll
-a----      18/5/2025  10:57 a. m.        3607552 esent.dll
-a----        1/4/2024  3:22 a. m.          68096 esentprf.dll
-a----      18/5/2025  10:57 a. m.         762368 esentutl.exe
-a----      18/5/2025  10:57 a. m.         623616 esevss.dll
-a----        1/4/2024  3:22 a. m.          30208 esrb.rs
-a----        1/4/2024  3:22 a. m.           2560 ETWCoreUIComponentsResources.dll
-a----        1/4/2024  3:22 a. m.          94208 ETWESEProviderResources.dll
-a----        1/4/2024  3:22 a. m.          41984 EtwRundown.dll
-a----        1/4/2024  3:22 a. m.         314880 eudcedit.exe
-a----        1/4/2024  3:22 a. m.          23552 eventcls.dll
-a----      17/6/2025  10:26 a. m.          34816 eventcreate.exe
-a----        1/4/2024  3:22 a. m.          17363 EventViewer_EventDetails.xsl
-a----       28/2/2025  8:24 a. m.          81408 eventvwr.exe
-a----        1/4/2024  3:22 a. m.         145127 eventvwr.msc
-a----      17/6/2025  10:26 a. m.         577024 evr.dll
-a----      18/5/2025  10:57 a. m.         300680 ExecModelClient.dll
-a----        1/4/2024  3:22 a. m.          29184 execmodelproxy.dll
-a----        1/4/2024  3:22 a. m.          39936 expand.exe
-a----      13/8/2025  10:55 a. m.        2701312 explorer.exe
-a----      13/8/2025  10:55 a. m.        2141696 ExplorerFrame.dll
-a----        1/4/2024  3:22 a. m.         380957 expsrv.dll
-a----       28/2/2025  8:24 a. m.         221184 ExSMime.dll
-a----        1/4/2024  3:22 a. m.          32256 extrac32.exe
-a----       28/2/2025  8:24 a. m.          19456 ExtrasXmlParser.dll
-a----        1/4/2024  3:22 a. m.           8704 f3ahvoas.dll
-a----        1/4/2024  3:22 a. m.          12288 FamilySafetyExt.dll
-a----      13/8/2025  10:55 a. m.         446304 Faultrep.dll
-a----        1/4/2024  3:22 a. m.          23040 fc.exe
-a----      13/8/2025  10:55 a. m.         614400 fcon.dll
-a----      13/8/2025  10:55 a. m.         116224 fdBth.dll
-a----        1/4/2024  3:22 a. m.          10240 fdBthProxy.dll
-a----        1/4/2024  3:22 a. m.          28160 FdDevQuery.dll
-a----       28/2/2025  8:23 a. m.         137728 fde.dll
-a----        1/4/2024  3:22 a. m.         134656 fdeploy.dll
-a----        1/4/2024  3:22 a. m.          49664 fdPnp.dll
-a----       28/2/2025  8:24 a. m.         169472 fdprint.dll
-a----        1/4/2024  3:22 a. m.          23040 fdProxy.dll
-a----      13/8/2025  10:54 a. m.         136192 fdSSDP.dll
-a----        1/4/2024  3:22 a. m.          93184 fdWCN.dll
-a----        1/4/2024  3:22 a. m.          25600 fdWNet.dll
-a----      18/5/2025  10:56 a. m.         131584 fdWSD.dll
-a----        8/7/2025  4:26 p. m.         224256 feclient.dll
-a----       28/2/2025  8:23 a. m.          54784 ffbroker.dll
-a----      13/8/2025  10:55 a. m.         285184 fidocredprov.dll
-a----       28/2/2025  8:24 a. m.         297984 filemgmt.dll
-a----        1/4/2024  3:22 a. m.          15360 find.exe
-a----        1/4/2024  3:22 a. m.          55808 findnetprinters.dll
-a----        1/4/2024  3:22 a. m.          31232 findstr.exe
-a----       28/2/2025  8:24 a. m.          13824 finger.exe
-a----      18/5/2025  10:58 a. m.         112128 fingerprintcredential.dll
-a----      13/8/2025  10:55 a. m.         521728 FirewallAPI.dll
-a----      18/5/2025  10:58 a. m.         305152 FirewallControlPanel.dll
-a----       28/2/2025  8:24 a. m.          19968 fixmapi.exe
-a----      13/8/2025  10:55 a. m.         997360 FlightSettings.dll
-a----        1/4/2024  3:22 a. m.          29528 fltLib.dll
-a----       28/2/2025  8:24 a. m.          26112 fltMC.exe
-a----      18/5/2025  10:57 a. m.         102856 fmifs.dll
-a----        1/4/2024  3:22 a. m.         167936 fms.dll
-a----        1/4/2024  3:22 a. m.         110592 Fondue.exe
-a----      13/8/2025  10:55 a. m.         911360 fontext.dll
-a----      13/8/2025  10:55 a. m.          50688 FontGlyphAnimator.dll
-a----       28/2/2025  8:24 a. m.         103424 fontsub.dll
-a----        1/4/2024  3:22 a. m.         116736 fontview.exe
-a----        1/4/2024  3:22 a. m.          41472 forfiles.exe
-a----        1/4/2024  3:22 a. m.          42496 format.com
-a----        1/4/2024  3:22 a. m.          37888 fpb.rs
-a----        1/4/2024  3:22 a. m.          97280 fphc.dll
-a----        1/4/2024  3:22 a. m.         199168 framedyn.dll
-a----      17/6/2025  10:27 a. m.         240640 framedynos.dll
-a----      13/8/2025  10:55 a. m.         564736 FrameServerClient.dll
-a----      13/8/2025  10:55 a. m.         286720 FrameServerMonitorClient.dll
-a----        1/4/2024  3:22 a. m.          69632 frprov.dll
-a----        1/4/2024  3:22 a. m.         144909 fsmgmt.msc
-a----      17/6/2025  10:26 a. m.         134656 fsquirt.exe
-a----      13/8/2025  10:55 a. m.         458240 fstx.dll
-a----        1/4/2024  3:22 a. m.         203696 fsutil.exe
-a----      13/8/2025  10:55 a. m.          27648 fsutilext.dll
-a----       28/2/2025  8:24 a. m.          54784 ftp.exe
-a----      18/5/2025  10:56 a. m.         153600 fundisc.dll
-a----      13/8/2025  10:55 a. m.        1071616 fveapi.dll
-a----      13/8/2025  10:55 a. m.         617472 fveapibase.dll
-a----       28/2/2025  8:24 a. m.          33792 fvecerts.dll
-a----      18/5/2025  10:58 a. m.         230912 fwbase.dll
-a----       28/2/2025  8:24 a. m.          55296 fwcfg.dll
-a----      13/8/2025  10:55 a. m.         333824 fwpolicyiomgr.dll
-a----      13/8/2025  10:55 a. m.         383488 FWPUCLNT.DLL
-a----      18/5/2025  10:57 a. m.         253952 FXSAPI.dll
-a----      18/5/2025  10:57 a. m.         108544 FXSCOM.dll
-a----      18/5/2025  10:57 a. m.         550912 FXSCOMEX.dll
-a----      18/5/2025  10:57 a. m.          65536 FXSEXT32.dll
-a----       28/2/2025  8:24 a. m.         925696 FXSRESM.dll
-a----      18/5/2025  10:57 a. m.         135168 FXSXP32.dll
-a----       28/2/2025  8:24 a. m.          52736 g711codc.ax
-a----       28/2/2025  8:24 a. m.         249856 GameBarPresenceWriter.exe
-a----       28/2/2025  8:24 a. m.          17408 GameBarPresenceWriter.proxy.dll
-a----        1/4/2024  3:22 a. m.          12800 GameChatOverlayExt.dll
-a----       14/3/2025  7:58 p. m.         110592 GameChatTranscription.dll
-a----      13/8/2025  10:55 a. m.         275800 GameInput.dll
-a----      13/8/2025  10:55 a. m.          83456 gamemode.dll
-a----      18/5/2025  10:58 a. m.         967168 GamePanel.exe
-a----       28/2/2025  8:24 a. m.          18944 GamePanelExternalHook.dll
-a----        1/4/2024  3:22 a. m.          20480 gameux.dll
-a----        1/4/2024  3:22 a. m.         123392 gamingtcui.dll
-a----        1/4/2024  3:22 a. m.          24006 gb2312.uce
-a----       28/2/2025  8:24 a. m.         125440 gcdef.dll
-a----      13/8/2025  10:55 a. m.         136952 gdi32.dll
-a----      13/8/2025  10:55 a. m.         982440 gdi32full.dll
-a----      13/8/2025  10:55 a. m.        1551872 GdiPlus.dll
-a----      17/6/2025  10:26 a. m.         115712 genpix.dll
-a----       28/2/2025  8:24 a. m.          64000 Geocommon.dll
-a----      13/8/2025  10:55 a. m.         390656 Geolocation.dll
-a----        1/4/2024  3:22 a. m.          67072 getmac.exe
-a----        1/4/2024  3:22 a. m.           9216 getuname.dll
-a----        1/4/2024  3:22 a. m.         406016 glmf32.dll
-a----      13/8/2025  10:55 a. m.         156160 globinputhost.dll
-a----        1/4/2024  3:22 a. m.         254976 glu32.dll
-a----      18/5/2025  10:58 a. m.          74240 gmsaclient.dll
-a----       31/3/2024  3:23 p. m.         276800 gnsdk_fp.dll
-a----       28/2/2025  8:24 a. m.         120832 gpapi.dll
-a----      13/8/2025  10:55 a. m.         588800 gpedit.dll
-a----       1/4/2024  12:30 p. m.         147439 gpedit.msc
-a----      13/8/2025  10:55 a. m.         668672 gpprefcl.dll
-a----       28/2/2025  8:24 a. m.          32768 gpprnext.dll
-a----      13/8/2025  10:55 a. m.         277504 gpresult.exe
-a----       1/4/2024  12:30 p. m.          44544 gpscript.dll
-a----       1/4/2024  12:30 p. m.          40960 gpscript.exe
-a----        1/4/2024  3:22 a. m.          21504 gptext.dll
-a----       14/3/2025  7:58 p. m.          26624 gpupdate.exe
-a----      13/8/2025  10:55 a. m.         213504 GraphicsCapture.dll
-a----        1/4/2024  3:22 a. m.          17920 grb.rs
-a----        1/4/2024  3:22 a. m.          17920 grpconv.exe
-a----        1/4/2024  3:22 a. m.          68096 hbaapi.dll
-a----        1/4/2024  3:22 a. m.          50688 hcproviders.dll
-a----        1/4/2024  3:22 a. m.          47992 HdcpHandler.dll
-a----        1/4/2024  3:22 a. m.         374272 hdwwiz.cpl
-a----        1/4/2024  3:22 a. m.          59904 hdwwiz.exe
-a----      17/6/2025  10:26 a. m.         296448 HeatCore.dll
-a----        1/4/2024  3:22 a. m.          10240 help.exe
-a----        1/4/2024  3:22 a. m.          55296 HelpPaneProxy.dll
-a----      18/5/2025  10:57 a. m.         166400 hgcpl.dll
-a----       14/3/2025  7:58 p. m.          16896 hh.exe
-a----      13/8/2025  10:55 a. m.         655360 hhctrl.ocx
-a----       14/3/2025  7:58 p. m.          46080 hhsetup.dll
-a----        1/4/2024  3:22 a. m.          27648 hid.dll
-a----        1/4/2024  3:22 a. m.          32768 hidphone.tsp
-a----        8/7/2025  4:26 p. m.          41472 hidserv.dll
-a----      18/5/2025  10:57 a. m.         129536 hlink.dll
-a----      18/5/2025  10:58 a. m.          70144 hmkd.dll
-a----       14/3/2025  7:58 p. m.         422040 hnetcfg.dll
-a----       14/3/2025  7:58 p. m.         230464 HNetCfgClient.dll
-a----        1/4/2024  3:22 a. m.          48640 hnetmon.dll
-a----       28/2/2025  8:24 a. m.          12288 HOSTNAME.EXE
-a----      17/6/2025  10:26 a. m.         110080 HrtfApo.dll
-a----       28/2/2025  8:24 a. m.        2381672 HrtfDspCpu.dll
-a----       28/2/2025  8:24 a. m.         342528 html.iec
-a----      13/8/2025  10:55 a. m.          59976 httpapi.dll
-a----       28/2/2025  8:24 a. m.          36352 htui.dll
-a----      18/5/2025  10:57 a. m.          97224 HvsiManagementApi.dll
-a----        1/4/2024  3:22 a. m.          22016 IA2ComProxy.dll
-a----        1/4/2024  3:22 a. m.         197632 iac25_32.ax
-a----       28/2/2025  8:24 a. m.          31232 ias.dll
-a----       28/2/2025  8:24 a. m.          75776 iasacct.dll
-a----        1/4/2024  3:22 a. m.          61952 iasads.dll
-a----        1/4/2024  3:22 a. m.          64512 iasdatastore.dll
-a----       28/2/2025  8:24 a. m.          84992 iashlpr.dll
-a----        1/4/2024  3:22 a. m.         606000 IasMigPlugin.dll
-a----       28/2/2025  8:24 a. m.         113664 iasnap.dll
-a----       28/2/2025  8:24 a. m.          50688 iaspolcy.dll
-a----       28/2/2025  8:24 a. m.         206848 iasrad.dll
-a----        1/4/2024  3:22 a. m.         140800 iasrecst.dll
-a----       28/2/2025  8:24 a. m.         212992 iassam.dll
-a----        1/4/2024  3:22 a. m.         361984 iassdo.dll
-a----       28/2/2025  8:24 a. m.         154112 iassvcs.dll
-a----       28/2/2025  8:24 a. m.          30720 icacls.exe
-a----        1/4/2024  3:22 a. m.          90624 iccvid.dll
-a----       28/2/2025  8:24 a. m.         232448 icm32.dll
-a----        1/4/2024  3:22 a. m.           2560 icmp.dll
-a----       28/2/2025  8:24 a. m.          22016 icmui.dll
-a----        1/4/2024  3:22 a. m.          12800 IconCodecService.dll
-a----       28/2/2025  8:24 a. m.          79360 icsigd.dll
-a----       28/2/2025  8:24 a. m.          23848 icsunattend.exe
-ar---      18/5/2025  10:57 a. m.        2183816 icu.dll
-ar---       28/2/2025  8:24 a. m.          24576 icuin.dll
-ar---       28/2/2025  8:24 a. m.          29184 icuuc.dll
-a----      18/5/2025  10:57 a. m.         114176 IdCtrls.dll
-a----        1/4/2024  3:22 a. m.          60458 ideograf.uce
-a----        1/4/2024  3:22 a. m.         128512 IDStore.dll
-a----       28/2/2025  8:24 a. m.         124416 IEAdvpack.dll
-a----       28/2/2025  8:24 a. m.         756736 ieapfltr.dll
-a----       28/2/2025  8:24 a. m.         350208 iedkcs32.dll
-a----      13/8/2025  10:55 a. m.        6657536 ieframe.dll
-a----      17/6/2025  10:26 a. m.          65536 iemigplugin.dll
-a----       28/2/2025  8:24 a. m.         128512 iepeers.dll
-a----      18/5/2025  10:57 a. m.         289792 ieproxy.dll
-a----        1/4/2024  3:22 a. m.          37888 IEProxyDesktop.dll
-a----       28/2/2025  8:24 a. m.          41472 iernonce.dll
-a----      13/8/2025  10:55 a. m.        2374408 iertutil.dll
-a----       28/2/2025  8:24 a. m.          72704 iesetup.dll
-a----        1/4/2024  3:22 a. m.          40448 iesysprep.dll
-a----      13/8/2025  10:55 a. m.         542208 ieui.dll
-a----        1/4/2024  3:22 a. m.           3329 ieuinit.inf
-a----        1/4/2024  3:22 a. m.          63488 ieUnatt.exe
-a----      13/8/2025  10:55 a. m.         158720 iexpress.exe
-a----        1/4/2024  3:22 a. m.          27648 ifmon.dll
-a----        1/4/2024  3:22 a. m.         198960 ifsutil.dll
-a----        1/4/2024  3:22 a. m.          14848 ifsutilx.dll
-a----        1/4/2024  3:22 a. m.          34720 imaadp32.acm
-a----      17/6/2025  10:26 a. m.         102864 imagehlp.dll
-a----        8/7/2025  4:26 p. m.           2560 imageres.dll
-a----        1/4/2024  3:22 a. m.           2560 imagesp1.dll
-a----        1/4/2024  3:22 a. m.         118784 imapi.dll
-a----        1/4/2024  3:22 a. m.         429056 imapi2.dll
-a----        1/4/2024  3:22 a. m.         781824 imapi2fs.dll
-a----      18/5/2025  10:57 a. m.          87040 ime_textinputhelpers.dll
-a----       28/2/2025  8:24 a. m.          46080 imgutil.dll
-a----        8/7/2025  4:26 p. m.         145200 imm32.dll
-a----        8/7/2025  4:26 p. m.         205824 IndexedDbLegacy.dll
-a----      13/8/2025  10:55 a. m.         954880 inetcomm.dll
-a----      13/8/2025  10:55 a. m.         482816 inetcpl.cpl
-a----        1/4/2024  3:22 a. m.          54272 inetmib1.dll
-a----       28/2/2025  8:24 a. m.          84992 INETRES.dll
-a----        1/4/2024  3:22 a. m.          12800 InfDefaultInstall.exe
-a----       28/2/2025  8:24 a. m.         229888 InkEd.dll
-a----      17/6/2025  10:27 a. m.         726016 InkObjCore.dll
-a----      13/8/2025  10:55 a. m.         356240 input.dll
-a----      13/8/2025  10:55 a. m.        1514920 InputHost.dll
-a----      13/8/2025  10:55 a. m.         134144 InputInjectionBroker.dll
-a----      13/8/2025  10:55 a. m.         702976 InputSwitch.dll
-a----      17/6/2025  10:26 a. m.          99840 InputSwitchToastHandler.exe
-a----        1/4/2024  3:22 a. m.         101376 inseng.dll
-a----      13/8/2025  10:55 a. m.        2309120 InstallService.dll
-a----      13/8/2025  10:55 a. m.         358400 InstallServiceTasks.dll
-a----      17/6/2025  10:27 a. m.           9216 instnm.exe
-a----      13/8/2025  10:55 a. m.          34314 IntegratedServicesRegionPolicySet.json
-a----        1/4/2024  6:57 p. m.         573640 IntelControlLib32.dll
-a----        1/4/2024  6:57 p. m.         480832 intel_gfx_api-x86.dll
-a----      18/5/2025  10:57 a. m.         186880 intl.cpl
-a----      17/6/2025  10:26 a. m.           2560 iologmsg.dll
-a----      13/8/2025  10:55 a. m.          33792 ipconfig.exe
-a----      13/8/2025  10:55 a. m.         147808 IPHLPAPI.DLL
-a----        1/4/2024  3:22 a. m.          36624 IpNatHlpClient.dll
-a----       28/2/2025  8:24 a. m.           2560 iprop.dll
-a----        8/7/2025  4:26 p. m.           9728 iprtprio.dll
-a----        8/7/2025  4:26 p. m.         528384 iprtrmgr.dll
-a----        1/4/2024  3:22 a. m.         335872 ipsecsnp.dll
-a----       28/2/2025  8:24 a. m.         460800 ipsmsnap.dll
-a----        1/4/2024  3:22 a. m.          11264 ir32_32.dll
-a----        1/4/2024  3:22 a. m.         197632 ir32_32original.dll
-a----        1/4/2024  3:22 a. m.          11776 ir41_32.ax
-a----        1/4/2024  3:22 a. m.         839680 ir41_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qc.dll
-a----        1/4/2024  3:22 a. m.         120320 ir41_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qcx.dll
-a----        1/4/2024  3:22 a. m.         338432 ir41_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          11776 ir50_32.dll
-a----        1/4/2024  3:22 a. m.         746496 ir50_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qc.dll
-a----        1/4/2024  3:22 a. m.         200192 ir50_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qcx.dll
-a----        1/4/2024  3:22 a. m.         183808 ir50_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          42944 iri.dll
-a----        1/4/2024  3:22 a. m.          29184 irprops.cpl
-a----       28/2/2025  8:24 a. m.          44544 iscsicli.exe
-a----       28/2/2025  8:24 a. m.          88064 iscsicpl.dll
-a----       28/2/2025  8:24 a. m.          10752 iscsicpl.exe
-a----       28/2/2025  8:24 a. m.          56320 iscsidsc.dll
-a----       28/2/2025  8:24 a. m.          10240 iscsied.dll
-a----       28/2/2025  8:24 a. m.          29696 iscsium.dll
-a----       28/2/2025  8:24 a. m.          69120 iscsiwmi.dll
-a----       28/2/2025  8:24 a. m.          98304 iscsiwmiv2.dll
-a----       28/2/2025  8:24 a. m.         112640 isoburn.exe
-a----       28/2/2025  8:24 a. m.         162304 itircl.dll
-a----      13/8/2025  10:55 a. m.         206848 itss.dll
-a----        1/4/2024  3:22 a. m.         146944 ivfsrc.ax
-a----        1/4/2024  3:22 a. m.          51712 iyuv_32.dll
-a----        1/4/2024  3:22 a. m.          19456 JavaScriptCollectionAgent.dll
-a----        1/4/2024  2:21 a. m.         273936 JHI.dll
-a----        1/4/2024  3:22 a. m.          51200 joinproviderol.dll
-a----      18/5/2025  10:57 a. m.         165376 joinutil.dll
-a----        1/4/2024  3:22 a. m.          92160 joy.cpl
-a----       28/2/2025  8:24 a. m.         518144 JpMapControl.dll
-a----      13/8/2025  10:55 a. m.         862208 jscript.dll
-a----      13/8/2025  10:55 a. m.        3860480 jscript9.dll
-a----      18/5/2025  10:58 a. m.         589824 jscript9diag.dll
-a----      13/8/2025  10:55 a. m.        4217856 jscript9Legacy.dll
-a----        8/7/2025  4:26 p. m.          15032 jsproxy.dll
-a----        1/4/2024  3:22 a. m.           6948 kanji_1.uce
-a----        1/4/2024  3:22 a. m.           8484 kanji_2.uce
-a----       28/2/2025  8:24 a. m.           7680 kbd101.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101a.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101b.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbd101c.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd103.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbd106.dll
-a----       28/2/2025  8:24 a. m.           7680 kbd106n.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDA1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDA2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDA3.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDADLM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDAL.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDARME.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdarmph.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdarmty.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDARMW.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdax2.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDAZE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZEL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBASH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBENE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBLR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBUG.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBULG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCA.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDCAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCHER.DLL
-a----       28/2/2025  8:24 a. m.          16896 KBDCHERP.DLL
-a----       28/2/2025  8:24 a. m.          10752 KBDCMK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCR.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV2.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDDV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDDZO.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDES.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDEST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDFA.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdfar.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDFC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFI.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDFI1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFR.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNA.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFTHRK.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGAE.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDGEO.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdgeoer.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeome.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdgeooa.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeoqw.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDGKL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGR1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDGRLND.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGTHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHAU.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHAW.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE220.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE319.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDHEB.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdhebl3.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdhebsi.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA3.DLL
-a----       28/2/2025  8:24 a. m.           9728 KBDHEPT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHU1.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdibm02.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDIBO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINASA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINBEN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINDEV.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDINEN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINGUJ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINHIN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINKAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINMAL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINMAR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINPUN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINTAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINTEL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDINUK2.DLL
-a----      18/5/2025  10:57 a. m.           8704 KBDINUK3.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIR.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIT142.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDIULAT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDJAV.DLL
-a----      17/6/2025  10:26 a. m.          14336 KBDJPN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKAZ.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDKHMR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKNI.DLL
-a----      17/6/2025  10:26 a. m.          13824 KBDKOR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKURD.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDKYR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLAO.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdlisub.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdlisus.dll
-a----       28/2/2025  8:24 a. m.           8192 kbdlk41a.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDLT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLV1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDLVST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMACST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMLT47.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMLT48.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMON.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONMO.DLL
-a----      18/5/2025  10:57 a. m.           7168 KBDMONS2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONST.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMYAN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNE.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec95.DLL
-a----       28/2/2025  8:24 a. m.          10240 kbdnecat.DLL
-a----       28/2/2025  8:24 a. m.           8704 kbdnecnt.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDNEPR.DLL
-a----       28/2/2025  8:24 a. m.           6656 kbdnko.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDNO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNO1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNSO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNTL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOGHAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLCH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDPASH.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdphags.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDPL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPL1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDRO.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROPR.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDRU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDRU1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDRUM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSL1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSFI.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSNO.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDSN1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSORA.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSOREX.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSORS1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSORST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSP.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSW.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSW09.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAILE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAJIK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTAT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH0.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH3.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRC.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRD.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTT102.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUQ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTURME.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTZM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDUKX.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDUR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUR1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDURDU.DLL
-a----      17/6/2025  10:26 a. m.           8192 KBDUS.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUSX.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUZB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDVNTC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDWOL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDYAK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYBA.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYCC.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDYCL.DLL
-a----      13/8/2025  10:55 a. m.         145168 kerb3961.dll
-a----      13/8/2025  10:55 a. m.         165376 KerbClientShared.dll
-a----      13/8/2025  10:55 a. m.        1042432 kerberos.dll
-a----      13/8/2025  10:55 a. m.          74968 kernel.appcore.dll
-a----      13/8/2025  10:55 a. m.         683216 kernel32.dll
-a----      13/8/2025  10:55 a. m.        2917264 KernelBase.dll
-a----       1/4/2024  12:30 p. m.          36272 KeyboardFilterCore.dll
-a----       1/4/2024  12:30 p. m.          51632 KeyboardFilterShim.dll
-a----       28/2/2025  8:24 a. m.          60416 KeyCredMgr.dll
-a----       28/2/2025  8:24 a. m.          69632 keyiso.dll
-a----        1/4/2024  3:22 a. m.          47104 keymgr.dll
-a----        1/4/2024  3:22 a. m.          39424 kmddsp.tsp
-a----        1/4/2024  3:22 a. m.          12876 korean.uce
-a----       28/2/2025  8:24 a. m.         276912 ksproxy.ax
-a----       28/2/2025  8:24 a. m.         104392 kstvtune.ax
-a----        1/4/2024  3:22 a. m.          23712 ksuser.dll
-a----       28/2/2025  8:24 a. m.         126896 Kswdmcap.ax
-a----        1/4/2024  3:22 a. m.          67488 ksxbar.ax
-a----        1/4/2024  3:22 a. m.          15872 ktmutil.exe
-a----        1/4/2024  3:22 a. m.          21504 ktmw32.dll
-a----        1/4/2024  3:22 a. m.          64000 l2gpstore.dll
-a----        1/4/2024  3:22 a. m.          62976 l2nacp.dll
-a----       1/4/2024  12:30 p. m.          74752 l3codeca.acm
-a----       1/4/2024  12:30 p. m.         196096 l3codecp.acm
-a----        1/4/2024  3:22 a. m.          15872 label.exe
-a----        8/7/2025  4:26 p. m.         144896 LampArray.dll
-a----      18/5/2025  10:57 a. m.         205112 LanguageOverlayUtil.dll
-a----       1/4/2024  12:30 p. m.           9216 LAPRXY.DLL
-a----      18/5/2025  10:57 a. m.          10752 LaunchTM.exe
-a----        8/7/2025  4:26 p. m.          54272 LaunchWinApp.exe
-a----        1/4/2024  3:22 a. m.         211938 lcphrase.tbl
-a----        1/4/2024  3:22 a. m.          24114 lcptr.tbl
-a----        1/4/2024  6:58 p. m.         738000 libmfxhw32.dll
-a----      20/10/2024  3:58 p. m.        1321016 libomp140.i386.dll
-a----      20/10/2024  3:58 p. m.        1320992 libomp140d.i386.dll
-a----        1/4/2024  6:58 p. m.         668584 libvpl.dll
-a----      13/8/2025  10:55 a. m.         951208 LicenseManager.dll
-a----       28/2/2025  8:24 a. m.          94720 LicenseManagerApi.dll
-a----      18/5/2025  10:58 a. m.         505344 LicensingDiagSpp.dll
-a----      13/8/2025  10:55 a. m.         701840 LicensingWinRT.dll
-a----        1/4/2024  3:22 a. m.          26624 licmgr10.dll
-a----        1/4/2024  3:22 a. m.          25600 linkinfo.dll
-a----       28/2/2025  8:23 a. m.          87552 loadperf.dll
-a----      18/5/2025  10:57 a. m.         861992 locale.nls
-a----       14/3/2025  7:57 p. m.         480768 localsec.dll
-a----        8/7/2025  4:26 p. m.         333312 LocationApi.dll
-a----       28/2/2025  8:24 a. m.          37888 LocationFrameworkInternalPS.dll
-a----       28/2/2025  8:24 a. m.          27456 LocationFrameworkPS.dll
-a----      17/6/2025  10:26 a. m.         332800 LockAppBroker.dll
-a----      17/6/2025  10:26 a. m.         307712 LockScreenData.dll
-a----       28/2/2025  8:24 a. m.          67584 lodctr.exe
-a----       1/4/2024  12:30 p. m.          90112 logagent.exe
-a----       28/2/2025  8:24 a. m.          66560 loghours.dll
-a----        1/4/2024  3:22 a. m.          86016 logman.exe
-a----      17/6/2025  10:27 a. m.         208184 logoncli.dll
-a----       28/2/2025  8:24 a. m.           2560 lpk.dll
-a----      13/8/2025  10:55 a. m.          25088 lsmproxy.dll
-a----      13/8/2025  10:55 a. m.          71680 luiapi.dll
-a----        1/4/2024  3:22 a. m.         144998 lusrmgr.msc
-a----        1/4/2024  3:22 a. m.          40448 lxutil.dll
-a----        1/4/2024  3:22 a. m.           2560 lz32.dll
-a----        1/4/2024  3:22 a. m.           9926 l_intl.nls
-a----        1/4/2024  3:22 a. m.          44544 Magnification.dll
-a----      13/8/2025  10:55 a. m.         751104 Magnify.exe
-a----       28/2/2025  8:24 a. m.          60928 main.cpl
-a----        1/4/2024  3:22 a. m.          69632 makecab.exe
-a----       28/2/2025  8:24 a. m.         441344 MapConfiguration.dll
-a----       28/2/2025  8:24 a. m.         181248 MapControlCore.dll
-a----       28/2/2025  8:24 a. m.           2560 MapControlStringsRes.dll
-a----       28/2/2025  8:24 a. m.        1912320 MapGeocoder.dll
-a----        8/7/2025  4:26 p. m.         138752 mapi32.dll
-a----        8/7/2025  4:26 p. m.         138752 mapistub.dll
-a----      13/8/2025  10:55 a. m.        2424320 MapRouter.dll
-a----       28/2/2025  8:24 a. m.          99328 MapsBtSvc.dll
-a----       28/2/2025  8:24 a. m.         160688 mavinject.exe
-a----      13/8/2025  10:55 a. m.         508928 MbaeApi.dll
-a----        8/7/2025  4:26 p. m.         921600 MbaeApiPublic.dll
-a----      18/5/2025  10:58 a. m.         477696 mbsmsapi.dll
-a----        1/4/2024  3:22 a. m.          71168 mbussdapi.dll
-a----      18/5/2025  10:58 a. m.          96768 mcbuilder.exe
-a----      31/3/2024  12:45 p. m.         147456 MCCSEngineShared.dll
-a----       28/2/2025  8:24 a. m.          86016 mciavi32.dll
-a----        1/4/2024  3:22 a. m.          41984 mcicda.dll
-a----        1/4/2024  3:22 a. m.          41984 mciqtz32.dll
-a----        1/4/2024  3:22 a. m.          25088 mciseq.dll
-a----        1/4/2024  3:22 a. m.          25600 mciwave.dll
-a----       28/2/2025  8:24 a. m.         923648 MCRecvSrc.dll
-a----        1/4/2024  3:22 a. m.          62464 mdminst.dll
-a----       14/3/2025  7:57 p. m.          34304 mdmlocalmanagement.dll
-a----      13/8/2025  10:55 a. m.         446464 mdmregistration.dll
-a----      17/6/2025  10:26 a. m.         857088 MessagingDataModel2.dll
-a----       16/9/2025  5:21 p. m.             71 MeWMIProv.log
-a----      13/8/2025  10:55 a. m.         499464 mf.dll
-a----      18/5/2025  10:57 a. m.          80896 mf3216.dll
-a----      18/5/2025  10:58 a. m.        1437464 mfAACEnc.dll
-a----      13/8/2025  10:55 a. m.        1316080 mfasfsrcsnk.dll
-a----        8/7/2025  4:26 p. m.         905992 mfaudiocnv.dll
-a----       11/6/2025  5:25 a. m.        4853888 mfc140.dll
-a----       11/6/2025  5:25 a. m.          51360 mfc140chs.dll
-a----       11/6/2025  5:25 a. m.          51280 mfc140cht.dll
-a----      20/10/2024  3:58 p. m.        9073208 mfc140d.dll
-a----       11/6/2025  5:25 a. m.          79984 mfc140deu.dll
-a----       11/6/2025  5:25 a. m.          70280 mfc140enu.dll
-a----       11/6/2025  5:25 a. m.          78976 mfc140esn.dll
-a----       11/6/2025  5:25 a. m.          79976 mfc140fra.dll
-a----       11/6/2025  5:25 a. m.          77936 mfc140ita.dll
-a----       11/6/2025  5:25 a. m.          59008 mfc140jpn.dll
-a----       11/6/2025  5:25 a. m.          58496 mfc140kor.dll
-a----       11/6/2025  5:25 a. m.          75912 mfc140rus.dll
-a----       11/6/2025  5:25 a. m.        4880464 mfc140u.dll
-a----      20/10/2024  3:58 p. m.        9145912 mfc140ud.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40u.dll
-a----      17/6/2025  10:26 a. m.        1265664 mfc42.dll
-a----      17/6/2025  10:26 a. m.        1185280 mfc42u.dll
-a----      13/8/2025  10:55 a. m.         678696 MFCaptureEngine.dll
-a----       11/6/2025  5:25 a. m.          87152 mfcm140.dll
-a----      20/10/2024  3:58 p. m.          99384 mfcm140d.dll
-a----       11/6/2025  5:25 a. m.          87120 mfcm140u.dll
-a----      20/10/2024  3:58 p. m.          98888 mfcm140ud.dll
-a----      13/8/2025  10:55 a. m.        3785512 mfcore.dll
-a----        1/4/2024  3:22 a. m.          29696 mfcsubs.dll
-a----      17/6/2025  10:26 a. m.         788288 mfds.dll
-a----      17/6/2025  10:26 a. m.         220672 MFDshowReverseBridge.dll
-a----       28/2/2025  8:24 a. m.         176640 mfdvdec.dll
-a----      18/5/2025  10:58 a. m.          70656 mferror.dll
-a----      18/5/2025  10:58 a. m.          46592 mfh263enc.dll
-a----        8/7/2025  4:26 p. m.         557568 mfh264enc.dll
-a----      13/8/2025  10:55 a. m.         209920 mfksproxy.dll
-a----      13/8/2025  10:55 a. m.        3811328 MFMediaEngine.dll
-a----      13/8/2025  10:55 a. m.         367616 mfmjpegdec.dll
-a----      13/8/2025  10:55 a. m.         884736 mfmkvsrcsnk.dll
-a----      17/6/2025  10:26 a. m.        1975168 mfmp4srcsnk.dll
-a----      13/8/2025  10:55 a. m.         999976 mfmpeg2srcsnk.dll
-a----       28/2/2025  8:24 a. m.         935456 mfnetcore.dll
-a----       28/2/2025  8:24 a. m.        1278288 mfnetsrc.dll
-a----       1/4/2024  12:30 p. m.        1087680 mfperfhelper.dll
-a----      13/8/2025  10:55 a. m.        1744808 mfplat.dll
-a----      13/8/2025  10:55 a. m.         523800 MFPlay.dll
-a----       28/2/2025  8:24 a. m.          44520 mfpmp.exe
-a----       28/2/2025  8:24 a. m.         113200 mfps.dll
-a----      13/8/2025  10:55 a. m.         769616 mfreadwrite.dll
-a----      13/8/2025  10:55 a. m.         549048 mfsensorgroup.dll
-a----      17/6/2025  10:26 a. m.        1451408 mfsrcsnk.dll
-a----      13/8/2025  10:55 a. m.        1369272 mfsvr.dll
-a----       1/4/2024  12:30 p. m.         352176 mftranscode.dll
-a----       1/4/2024  12:30 p. m.          87176 mfvdsp.dll
-a----       1/4/2024  12:30 p. m.          40960 mfvfw.dll
-a----       28/2/2025  8:24 a. m.         243712 MFWMAAEC.DLL
-a----        1/4/2024  6:55 p. m.       20707960 mfxplugin32_hw.dll
-a----        1/4/2024  3:22 a. m.          19456 mgmtapi.dll
-a----        1/4/2024  3:22 a. m.         103936 mi.dll
-a----        1/4/2024  3:22 a. m.          74240 mibincodec.dll
-a----      13/8/2025  10:54 a. m.         163840 Microsoft.Bluetooth.Proxy.dll
-a----      13/8/2025  10:55 a. m.         600064 Microsoft.Internal.FrameworkUdk.System.dll
-a----        1/4/2024  3:22 a. m.          74392 Microsoft.Internal.WarpPal.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Management.Infrastructure.Native.Unmanaged.dll
-a----      13/8/2025  10:55 a. m.        1513856 Microsoft.Uev.AppAgent.dll
-a----       28/2/2025  8:24 a. m.          51200 Microsoft.Uev.Office2010CustomActions.dll
-a----      13/8/2025  10:55 a. m.         399360 Microsoft.Uev.Office2013CustomActions.dll
-a----        1/4/2024  3:22 a. m.          15360 Microsoft.Windows.Storage.Core.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Windows.Storage.StorageBusCache.dll
-a----        8/7/2025  4:27 p. m.         240640 MicrosoftAccountTokenProvider.dll
-a----      13/8/2025  10:55 a. m.         469504 MicrosoftAccountWAMExtension.dll
-a----       28/2/2025  8:23 a. m.          21504 midimap.dll
-a----        1/4/2024  3:22 a. m.         102832 migisol.dll
-a----       28/2/2025  8:24 a. m.         183296 miguiresource.dll
-a----        1/4/2024  3:22 a. m.          62464 mimefilt.dll
-a----        1/4/2024  3:22 a. m.         120832 mimofcodec.dll
-a----        1/4/2024  3:22 a. m.          18944 MinstoreEvents.dll
-a----      18/5/2025  10:58 a. m.         913920 MiracastReceiver.dll
-a----      18/5/2025  10:58 a. m.          76288 MiracastReceiverExt.dll
-a----        1/4/2024  3:22 a. m.          33792 MirrorDrvCompat.dll
-a----      13/8/2025  10:55 a. m.        2972064 mispace.dll
-a----        1/4/2024  3:22 a. m.          78336 MitigationConfiguration.dll
-a----       14/3/2025  7:58 p. m.         188416 miutils.dll
-a----        1/4/2024  3:22 a. m.         673088 mlang.dat
-a----        1/4/2024  3:22 a. m.         203264 mlang.dll
-a----      13/8/2025  10:55 a. m.        1542656 mmc.exe
-a----        1/4/2024  3:24 a. m.           3103 mmc.exe.config
-a----        8/7/2025  4:26 p. m.         154624 mmcbase.dll
-a----      13/8/2025  10:55 a. m.        1789440 mmcndmgr.dll
-a----        8/7/2025  4:26 p. m.         120832 mmcshext.dll
-a----      13/8/2025  10:55 a. m.         527920 MMDevAPI.dll
-a----       28/2/2025  8:24 a. m.        1390080 mmgaclient.dll
-a----        1/4/2024  3:22 a. m.          52736 mmgaproxystub.dll
-a----       28/2/2025  8:24 a. m.        1065984 mmgaserver.exe
-a----        1/4/2024  3:22 a. m.           3584 mmres.dll
-a----      18/5/2025  10:58 a. m.         301568 mmsys.cpl
-a----      18/5/2025  10:57 a. m.          82944 mobilenetworking.dll
-a----        1/4/2024  3:22 a. m.          97280 mobsync.exe
-a----        1/4/2024  3:22 a. m.          27648 mode.com
-a----       28/2/2025  8:24 a. m.         171520 modemui.dll
-a----        1/4/2024  3:22 a. m.          25088 more.com
-a----        1/4/2024  3:22 a. m.           2560 moricons.dll
-a----       28/2/2025  8:24 a. m.          88576 MosHostClient.dll
-a----      17/6/2025  10:26 a. m.          91136 MosStorage.dll
-a----        1/4/2024  3:22 a. m.          15872 mountvol.exe
-a----      17/6/2025  10:26 a. m.          96648 MP3DMOD.DLL
-a----       1/4/2024  12:30 p. m.         272128 MP43DECD.DLL
-a----        8/7/2025  4:26 p. m.         352288 MP4SDECD.DLL
-a----      17/6/2025  10:27 a. m.          80816 Mpeg2Data.ax
-a----       28/2/2025  8:24 a. m.          79304 MpeHttpExt.dll
-a----       28/2/2025  8:24 a. m.         229808 mpg2splt.ax
-a----       28/2/2025  8:24 a. m.         273288 MPG4DECD.DLL
-a----       28/2/2025  8:24 a. m.          95136 mpr.dll
-a----      13/8/2025  10:55 a. m.         458752 mprapi.dll
-a----        8/7/2025  4:26 p. m.         748544 mprddm.dll
-a----        8/7/2025  4:26 p. m.         411648 mprdim.dll
-a----        1/4/2024  3:22 a. m.          13312 mprext.dll
-a----       28/2/2025  8:24 a. m.         115712 mprmsg.dll
-a----       28/2/2025  8:24 a. m.          14848 MRINFO.EXE
-a----      13/8/2025  10:55 a. m.         921504 MrmCoreR.dll
-a----      13/8/2025  10:55 a. m.         330112 MrmDeploy.dll
-a----      13/8/2025  10:55 a. m.         651776 MrmIndexer.dll
-a----        1/4/2024  3:22 a. m.          15360 mrt100.dll
-a----        1/4/2024  3:22 a. m.          16896 mrt_map.dll
-a----        1/4/2024  3:22 a. m.          50688 ms3dthumbnailprovider.dll
-a----      18/5/2025  10:58 a. m.         121344 msaatext.dll
-a----      17/6/2025  10:26 a. m.         204800 MSAC3ENC.DLL
-a----       28/2/2025  8:23 a. m.          97704 msacm32.dll
-a----       28/2/2025  8:24 a. m.          28160 msacm32.drv
-a----        1/4/2024  3:22 a. m.          34048 msadp32.acm
-a----        1/4/2024  3:22 a. m.           2560 msafd.dll
-a----       1/4/2024  12:30 p. m.          51200 MSAlacDecoder.dll
-a----       1/4/2024  12:30 p. m.          57344 MSAlacEncoder.dll
-a----       1/4/2024  12:30 p. m.         136704 MSAMRNBDecoder.dll
-a----       1/4/2024  12:30 p. m.         215040 MSAMRNBEncoder.dll
-a----       1/4/2024  12:30 p. m.          26112 MSAMRNBSink.dll
-a----       1/4/2024  12:30 p. m.          99840 MSAMRNBSource.dll
-a----      13/8/2025  10:55 a. m.          52256 msasn1.dll
-a----      13/8/2025  10:55 a. m.         866192 MSAudDecMFT.dll
-a----        8/7/2025  4:26 p. m.         155648 msaudite.dll
-a----        1/4/2024  3:22 a. m.          34816 msauserext.dll
-a----      18/5/2025  10:58 a. m.         273920 mscandui.dll
-a----        1/4/2024  3:22 a. m.          12288 mscat32.dll
-a----       28/2/2025  8:25 a. m.         235520 msclmd.dll
-a----      13/8/2025  10:55 a. m.         680824 mscms.dll
-a----      18/5/2025  10:58 a. m.         327168 mscoree.dll
-a----        1/4/2024  3:22 a. m.          19968 mscorier.dll
-a----        1/4/2024  3:22 a. m.          83848 mscories.dll
-a----        1/4/2024  3:22 a. m.           2560 mscpx32r.dLL
-a----        1/4/2024  3:22 a. m.          14848 mscpxl32.dLL
-a----      13/8/2025  10:55 a. m.        1159040 msctf.dll
-a----        1/4/2024  3:22 a. m.           9216 msctfime.ime
-a----      18/5/2025  10:58 a. m.          71168 MsCtfMonitor.dll
-a----      18/5/2025  10:58 a. m.          70144 msctfp.dll
-a----      18/5/2025  10:58 a. m.         118784 msctfui.dll
-a----      18/5/2025  10:58 a. m.         689152 msctfuimanager.dll
-a----        1/4/2024  3:22 a. m.         152064 msdadiag.dll
-a----       28/2/2025  8:23 a. m.         137728 msdart.dll
-a----        1/4/2024  3:22 a. m.           5120 msdatsrc.tlb
-a----       28/2/2025  8:24 a. m.         459056 msdelta.dll
-a----        1/4/2024  3:22 a. m.          33000 msdmo.dll
-a----        1/4/2024  3:22 a. m.         450048 msdrm.dll
-a----       28/2/2025  8:24 a. m.         440320 msdt.exe
-a----      13/8/2025  10:55 a. m.         811008 msdtcprx.dll
-a----      13/8/2025  10:55 a. m.          13312 msdtcspoffln.dll
-a----      13/8/2025  10:55 a. m.         335872 msdtcuiu.dll
-a----        1/4/2024  3:22 a. m.          22528 msdtcVSp1res.dll
-a----      17/6/2025  10:27 a. m.          79800 MSDvbNP.ax
-a----      17/6/2025  10:26 a. m.           5632 msdxm.ocx
-a----       31/3/2024  3:29 p. m.          44032 msdxm.tlb
-a----        1/4/2024  3:22 a. m.         409600 msexch40.dll
-a----        1/4/2024  3:22 a. m.         343040 msexcl40.dll
-a----       28/2/2025  8:24 a. m.         683008 msfeeds.dll
-a----       28/2/2025  8:24 a. m.          68096 msfeedsbs.dll
-a----        1/4/2024  3:22 a. m.          13824 msfeedssync.exe
-a----       28/2/2025  8:24 a. m.         391168 MSFlacDecoder.dll
-a----       28/2/2025  8:24 a. m.         282624 MSFlacEncoder.dll
-a----      13/8/2025  10:55 a. m.        2883072 msftedit.dll
-a----        1/4/2024  3:22 a. m.          26400 msg711.acm
-a----       28/2/2025  8:24 a. m.          39376 msgsm32.acm
-a----       28/2/2025  8:24 a. m.          13312 mshta.exe
-a----      13/8/2025  10:55 a. m.       18721280 mshtml.dll
-a----       14/3/2025  7:58 p. m.        2755584 mshtml.tlb
-a----        1/4/2024  3:22 a. m.          64000 MshtmlDac.dll
-a----       28/2/2025  8:24 a. m.          80896 mshtmled.dll
-a----      17/6/2025  10:26 a. m.          49152 mshtmler.dll
-a----      13/8/2025  10:55 a. m.        2882448 msi.dll
-a----        1/4/2024  3:22 a. m.          15872 msidcrl40.dll
-a----       28/2/2025  8:23 a. m.          52736 msident.dll
-a----        1/4/2024  3:22 a. m.           9728 msidle.dll
-a----        1/4/2024  3:22 a. m.           5120 msidntld.dll
-a----      17/6/2025  10:26 a. m.         278016 msieftp.dll
-a----       28/2/2025  8:24 a. m.         145920 msiexec.exe
-a----      13/8/2025  10:55 a. m.         473088 msihnd.dll
-a----      18/5/2025  10:57 a. m.          17920 msiltcfg.dll
-a----       28/2/2025  8:24 a. m.           7168 msimg32.dll
-a----      13/8/2025  10:55 a. m.          26112 msimsg.dll
-a----        1/4/2024  3:22 a. m.          38400 msimtf.dll
-a----      13/8/2025  10:55 a. m.         348672 msinfo32.exe
-a----      18/5/2025  10:57 a. m.          55296 msisip.dll
-a----      13/8/2025  10:55 a. m.         205312 msIso.dll
-a----        1/4/2024  3:22 a. m.          10240 msiwer.dll
-a----        1/4/2024  3:22 a. m.        1318912 msjet40.dll
-a----        1/4/2024  3:22 a. m.         518144 msjetoledb40.dll
-a----        1/4/2024  3:22 a. m.           8704 msjint40.dll
-a----        1/4/2024  3:22 a. m.          83968 msjter40.dll
-a----        1/4/2024  3:22 a. m.         290816 msjtes40.dll
-a----      18/5/2025  10:58 a. m.         172032 mskeyprotcli.dll
-a----       28/2/2025  8:24 a. m.          52736 mskeyprotect.dll
-a----        1/4/2024  3:22 a. m.         164352 msls31.dll
-a----        1/4/2024  3:22 a. m.         241664 msltus40.dll
-a----        8/7/2025  4:26 p. m.         883272 msmpeg2ac3dec.dll
-a----      13/8/2025  10:55 a. m.         586752 msmpeg2adec.dll
-a----        8/7/2025  4:26 p. m.         780288 MSMPEG2ENC.DLL
-a----      13/8/2025  10:55 a. m.        2702360 msmpeg2vdec.dll
-a----      17/6/2025  10:27 a. m.         223176 MSNP.ax
-a----        8/7/2025  4:26 p. m.          64000 msobjs.dll
-a----      24/7/2019  10:43 a. m.          79736 msodbcdiag17.dll
-a----      24/7/2019  10:44 a. m.        1665400 msodbcsql17.dll
-a----       28/2/2025  8:24 a. m.          98816 msoert2.dll
-a----       28/6/2022  8:52 p. m.        2308096 msoledbsql.dll
-a----       1/4/2024  12:30 p. m.         150016 MSOpusDecoder.dll
-a----        1/4/2024  3:22 a. m.           2560 msorc32r.dll
-a----        1/4/2024  3:22 a. m.         162816 msorcl32.dll
-a----       28/2/2025  8:24 a. m.          48432 mspatcha.dll
-a----       28/2/2025  8:24 a. m.          67584 mspatchc.dll
-a----        1/4/2024  3:22 a. m.         377344 mspbde40.dll
-a----      13/8/2025  10:55 a. m.        1498624 MSPhotography.dll
-a----       28/2/2025  8:24 a. m.          48128 msports.dll
-a----      17/6/2025  10:26 a. m.          77312 msra.exe
-a----       28/2/2025  8:24 a. m.           7680 MsraLegacy.tlb
-a----       28/2/2025  8:24 a. m.          10752 msrating.dll
-a----        1/4/2024  3:22 a. m.         314368 msrd2x40.dll
-a----        1/4/2024  3:22 a. m.         354304 msrd3x40.dll
-a----        1/4/2024  3:22 a. m.         152064 msrdc.dll
-a----        1/4/2024  3:22 a. m.          52224 MsRdpWebAccess.dll
-a----        1/4/2024  3:22 a. m.         616960 msrepl40.dll
-a----       28/2/2025  8:24 a. m.          17408 msrle32.dll
-a----      13/8/2025  10:55 a. m.         119808 msscntrs.dll
-a----        1/4/2024  3:22 a. m.         103936 msscript.ocx
-a----      18/5/2025  10:58 a. m.          83968 mssign32.dll
-a----        1/4/2024  3:22 a. m.           9728 mssip32.dll
-a----      13/8/2025  10:55 a. m.          98816 mssitlb.dll
-a----      13/8/2025  10:55 a. m.        1081344 MsSpellCheckingFacility.dll
-a----      13/8/2025  10:55 a. m.         202752 mssph.dll
-a----      13/8/2025  10:55 a. m.          59904 mssprxy.dll
-a----      13/8/2025  10:55 a. m.        2579456 mssrch.dll
-a----      13/8/2025  10:55 a. m.         306176 mssvp.dll
-a----        1/4/2024  3:22 a. m.         117248 mstask.dll
-a----        1/4/2024  3:22 a. m.         273920 mstext40.dll
-a----      13/8/2025  10:55 a. m.        1214464 mstsc.exe
-a----      13/8/2025  10:55 a. m.        8334848 mstscax.dll
-a----      18/5/2025  10:58 a. m.         228352 msutb.dll
-a----      13/8/2025  10:55 a. m.         519040 msv1_0.dll
-a----        1/4/2024  3:22 a. m.        1436032 msvbvm60.dll
-a----       14/3/2025  7:58 p. m.          66048 msvcirt.dll
-a----       18/3/2010  8:15 a. m.         421200 msvcp100.dll
-a----       26/7/2012  6:08 p. m.         534480 msvcp110.dll
-a----        1/4/2024  3:22 a. m.         425552 msvcp110_win.dll
-a----       5/10/2013  1:38 a. m.         455328 msvcp120.dll
-a----        1/4/2024  3:22 a. m.         485576 msvcp120_clr0400.dll
-a----       11/6/2025  5:25 a. m.         447616 msvcp140.dll
-a----      20/10/2024  3:58 p. m.         721976 msvcp140d.dll
-a----      20/10/2024  3:58 p. m.          90168 msvcp140d_atomic_wait.dll
-a----      20/10/2024  3:58 p. m.          22088 msvcp140d_codecvt_ids.dll
-a----       11/6/2025  5:25 a. m.          33896 msvcp140_1.dll
-a----      20/10/2024  3:58 p. m.          25656 msvcp140_1d.dll
-a----       11/6/2025  5:25 a. m.         294992 msvcp140_2.dll
-a----      20/10/2024  3:58 p. m.         295992 msvcp140_2d.dll
-a----       11/6/2025  5:25 a. m.          47240 msvcp140_atomic_wait.dll
-a----        1/4/2024  3:22 a. m.         439200 msvcp140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          30824 msvcp140_codecvt_ids.dll
-a----        1/4/2024  3:22 a. m.         467456 msvcp60.dll
-a----      13/8/2025  10:55 a. m.         505736 msvcp_win.dll
-a----       18/3/2010  8:15 a. m.         770384 msvcr100.dll
-a----        1/4/2024  3:22 a. m.          12704 msvcr100_clr0400.dll
-a----       26/7/2012  6:08 p. m.         862664 msvcr110.dll
-a----       5/10/2013  1:38 a. m.         970912 msvcr120.dll
-a----        1/4/2024  3:22 a. m.         987840 msvcr120_clr0400.dll
-a----      13/8/2025  10:55 a. m.         809408 msvcrt.dll
-a----        1/4/2024  3:22 a. m.         253952 msvcrt20.dll
-a----        1/4/2024  3:22 a. m.          60928 msvcrt40.dll
-a----        1/4/2024  3:22 a. m.         128512 msvfw32.dll
-a----       28/2/2025  8:24 a. m.          37888 msvidc32.dll
-a----      18/5/2025  10:58 a. m.        2192384 MSVidCtl.dll
-a----       28/2/2025  8:24 a. m.         585208 MSVideoDSP.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVP9DEC.dll
-a----      13/8/2025  10:55 a. m.        1153344 msvproc.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVPXENC.dll
-a----       14/3/2025  7:58 p. m.         209240 MSWB7.dll
-a----        1/4/2024  3:22 a. m.         866816 mswdat10.dll
-a----       1/4/2024  12:30 p. m.         346112 mswmdm.dll
-a----      13/8/2025  10:55 a. m.         327584 mswsock.dll
-a----        1/4/2024  3:22 a. m.         640512 mswstr10.dll
-a----        1/4/2024  3:22 a. m.         476672 msxbde40.dll
-a----      18/5/2025  10:58 a. m.        1371648 msxml3.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml3r.dll
-a----      18/5/2025  10:58 a. m.        1820784 msxml6.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml6r.dll
-a----        1/4/2024  3:22 a. m.          26624 msyuv.dll
-a----      13/8/2025  10:55 a. m.         223648 MTF.dll
-a----       28/2/2025  8:24 a. m.         125440 mtstocom.exe
-a----      13/8/2025  10:55 a. m.         440832 mtxclu.dll
-a----        1/4/2024  3:22 a. m.          26112 mtxdm.dll
-a----        1/4/2024  3:22 a. m.           8704 mtxex.dll
-a----        1/4/2024  3:22 a. m.          30720 mtxlegih.dll
-a----      17/6/2025  10:26 a. m.         147456 mtxoci.dll
-a----       28/2/2025  8:24 a. m.          15872 muifontsetup.dll
-a----      18/5/2025  10:57 a. m.          72704 MuiUnattend.exe
-a----       28/2/2025  8:24 a. m.          91648 mycomput.dll
-a----        1/4/2024  3:22 a. m.          44032 mydocs.dll
-a----      13/8/2025  10:55 a. m.          55192 NAPCRYPT.DLL
-a----        1/4/2024  3:22 a. m.          69272 NapiNSP.dll
-a----      18/5/2025  10:58 a. m.         839680 NaturalLanguage6.dll
-a----       1/4/2024  12:30 p. m.          20480 NcaApi.dll
-a----        1/4/2024  3:22 a. m.          21504 NcdProp.dll
-a----        1/4/2024  3:22 a. m.          39936 nci.dll
-a----      17/6/2025  10:27 a. m.          60928 ncobjapi.dll
-a----        1/4/2024  3:22 a. m.         100864 ncpa.cpl
-a----      13/8/2025  10:55 a. m.         154016 ncrypt.dll
-a----      13/8/2025  10:55 a. m.         434688 ncryptprov.dll
-a----       28/2/2025  8:24 a. m.         124016 ncryptsslp.dll
-a----       28/2/2025  8:24 a. m.          66048 ndadmin.exe
-a----        1/4/2024  3:22 a. m.          10752 nddeapi.dll
-a----      13/8/2025  10:55 a. m.         301568 ndfapi.dll
-a----        1/4/2024  3:22 a. m.          36864 ndfetw.dll
-a----        1/4/2024  3:22 a. m.            565 NdfEventView.xml
-a----        1/4/2024  3:22 a. m.          86016 ndfhcdiscovery.dll
-a----        1/4/2024  3:22 a. m.          20992 ndproxystub.dll
-a----        8/7/2025  4:26 p. m.         128512 negoexts.dll
-a----      17/6/2025  10:26 a. m.          50688 net.exe
-a----        1/4/2024  3:22 a. m.         143872 net1.exe
-a----        1/4/2024  3:22 a. m.          75928 netapi32.dll
-a----        1/4/2024  3:22 a. m.          16384 netbios.dll
-a----        1/4/2024  3:22 a. m.          23552 netbtugc.exe
-a----       28/2/2025  8:24 a. m.         181760 netcenter.dll
-a----        1/4/2024  3:22 a. m.          67072 NetCfgNotifyObjectHost.exe
-a----        1/4/2024  3:22 a. m.          88480 netcfgx.dll
-a----        1/4/2024  3:22 a. m.         255488 netdiagfx.dll
-a----       28/2/2025  8:24 a. m.          88064 NetDriverInstall.dll
-a----      17/6/2025  10:26 a. m.          20480 netevent.dll
-a----      18/5/2025  10:58 a. m.          94720 netfxperf.dll
-a----      17/6/2025  10:26 a. m.           2560 neth.dll
-a----        8/7/2025  4:26 p. m.         137728 netid.dll
-a----      13/8/2025  10:55 a. m.         179712 netiohlp.dll
-a----       28/2/2025  8:24 a. m.          29184 netiougc.exe
-a----       28/2/2025  8:23 a. m.         158720 netjoin.dll
-a----      13/8/2025  10:55 a. m.         862208 netlogon.dll
-a----      17/6/2025  10:26 a. m.           2560 netmsg.dll
-a----      17/6/2025  10:26 a. m.         207872 netplwiz.dll
-a----       28/2/2025  8:23 a. m.          38400 Netplwiz.exe
-a----        8/7/2025  4:26 p. m.         354816 netprofm.dll
-a----        1/4/2024  3:22 a. m.          55296 netprovfw.dll
-a----        1/4/2024  3:22 a. m.          57856 netprovisionsp.dll
-a----      13/8/2025  10:55 a. m.         171392 NetSetupApi.dll
-a----      13/8/2025  10:55 a. m.         650624 NetSetupEngine.dll
-a----      17/6/2025  10:26 a. m.         405504 NetSetupShim.dll
-a----      13/8/2025  10:55 a. m.          87040 netsh.exe
-a----      18/5/2025  10:58 a. m.         463872 netshell.dll
-a----      13/8/2025  10:55 a. m.          38912 NETSTAT.EXE
-a----      13/8/2025  10:55 a. m.         464384 nettrace.dll
-a----      13/8/2025  10:55 a. m.         137960 nettracehelper.dll
-a----       28/2/2025  8:24 a. m.          39328 netutils.dll
-a----      18/5/2025  10:57 a. m.         113152 NetworkCollectionAgent.dll
-a----        1/4/2024  3:22 a. m.          70144 networkexplorer.dll
-a----      31/3/2024  12:46 p. m.         107520 networkhelper.dll
-a----        1/4/2024  3:22 a. m.          52736 networkitemfactory.dll
-a----      13/8/2025  10:55 a. m.         267264 newdev.dll
-a----       28/2/2025  8:24 a. m.          68096 newdev.exe
-a----      13/8/2025  10:55 a. m.         614912 ngccredprov.dll
-a----      18/5/2025  10:58 a. m.         176640 ngckeyenum.dll
-a----      13/8/2025  10:55 a. m.         155136 ngcksp.dll
-a----        1/4/2024  3:22 a. m.          64512 ngclocal.dll
-a----      13/8/2025  10:55 a. m.         397312 ngcutils.dll
-a----      13/8/2025  10:55 a. m.         382464 ninput.dll
-a----      13/8/2025  10:55 a. m.          24064 nlaapi.dll
-a----      13/8/2025  10:55 a. m.         127488 nlansp_c.dll
-a----      13/8/2025  10:55 a. m.         199064 nlhtml.dll
-a----       28/2/2025  8:23 a. m.         158208 nlmgp.dll
-a----      13/8/2025  10:55 a. m.          19456 nlmproxy.dll
-a----      13/8/2025  10:55 a. m.          17920 nlmsprep.dll
-a----        8/7/2025  4:26 p. m.          94592 nlsbres.dll
-a----        1/4/2024  3:22 a. m.        1541120 NlsData0000.dll
-a----      18/5/2025  10:58 a. m.        9604096 NlsData000a.dll
-a----       28/2/2025  8:24 a. m.          10752 Nlsdl.dll
-a----      18/5/2025  10:58 a. m.         185344 NmaDirect.dll
-a----        1/4/2024  3:24 a. m.            741 NOISE.DAT
-a----      18/5/2025  10:58 a. m.          79872 noise.dll
-a----        1/4/2024  3:22 a. m.           5120 normaliz.dll
-a----      18/5/2025  10:58 a. m.         307200 notepad.exe
-a----        1/4/2024  3:22 a. m.          48640 npmproxy.dll
-a----        8/7/2025  4:26 p. m.         173056 NPSM.dll
-a----      18/5/2025  10:58 a. m.         132096 NPSMDesktopProvider.dll
-a----       28/2/2025  8:24 a. m.           8192 nrtapi.dll
-a----      13/8/2025  10:55 a. m.          83208 nshdnsclient.dll
-a----      13/8/2025  10:55 a. m.          86816 nshhttp.dll
-a----        1/4/2024  3:22 a. m.         335360 nshipsec.dll
-a----      13/8/2025  10:55 a. m.         673792 nshwfp.dll
-a----      13/8/2025  10:55 a. m.          21752 nsi.dll
-a----      13/8/2025  10:55 a. m.          79360 nslookup.exe
-a----       28/2/2025  8:24 a. m.         164272 ntasn1.dll
-a----      13/8/2025  10:55 a. m.        1812520 ntdll.dll
-a----        1/4/2024  3:22 a. m.          99328 ntdsapi.dll
-a----       28/2/2025  8:24 a. m.          67584 ntlanman.dll
-a----        1/4/2024  3:22 a. m.          17920 ntlanui2.dll
-a----      13/8/2025  10:55 a. m.          59992 NtlmShared.dll
-a----      17/6/2025  10:27 a. m.         156104 ntmarta.dll
-a----      13/8/2025  10:55 a. m.         391168 ntprint.dll
-a----       28/2/2025  8:24 a. m.          62464 ntprint.exe
-a----      13/8/2025  10:55 a. m.         533504 ntshrui.dll
-a----      17/6/2025  10:27 a. m.          16896 ntvdm64.dll
-a----        1/4/2024  3:22 a. m.         571904 objsel.dll
-a----       28/2/2025  8:24 a. m.         131584 occache.dll
-a----      13/8/2025  10:55 a. m.         200704 ocsetapi.dll
-a----      18/5/2025  10:58 a. m.         659456 odbc32.dll
-a----      18/5/2025  10:58 a. m.          72704 odbcad32.exe
-a----        1/4/2024  3:22 a. m.          41472 odbcbcp.dll
-a----       28/2/2025  8:24 a. m.          24576 odbcconf.dll
-a----        1/4/2024  3:22 a. m.          22016 odbcconf.exe
-a----        1/4/2024  3:22 a. m.           4453 odbcconf.rsp
-a----        1/4/2024  3:22 a. m.         111104 odbccp32.dll
-a----        1/4/2024  3:22 a. m.          72192 odbccr32.dll
-a----        1/4/2024  3:22 a. m.          73216 odbccu32.dll
-a----       28/2/2025  8:24 a. m.         225280 odbcint.dll
-a----        1/4/2024  3:22 a. m.          10752 odbcji32.dll
-a----        1/4/2024  3:22 a. m.         325120 odbcjt32.dll
-a----        1/4/2024  3:22 a. m.         129024 odbctrac.dll
-a----        1/4/2024  3:22 a. m.           9216 oddbse32.dll
-a----        1/4/2024  3:22 a. m.           9216 odexl32.dll
-a----        1/4/2024  3:22 a. m.           9216 odfox32.dll
-a----        1/4/2024  3:22 a. m.           9216 odpdx32.dll
-a----        1/4/2024  3:22 a. m.           9216 odtext32.dll
-a----      17/6/2025  10:26 a. m.          99248 oemlicense.dll
-a----      13/8/2025  10:55 a. m.         312224 offfilt.dll
-a----      17/6/2025  10:26 a. m.          94128 offlinelsa.dll
-a----       28/2/2025  8:24 a. m.         251296 offlinesam.dll
-a----       14/3/2025  7:58 p. m.          67072 offreg.dll
-a----        1/4/2024  3:22 a. m.          38400 oflc-nz.rs
-a----        1/4/2024  3:22 a. m.           8960 ole2.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2disp.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2nls.dll
-a----      13/8/2025  10:55 a. m.        1417808 ole32.dll
-a----      13/8/2025  10:55 a. m.         379904 oleacc.dll
-a----       14/3/2025  7:58 p. m.          10752 oleacchooks.dll
-a----      17/6/2025  10:26 a. m.           4608 oleaccrc.dll
-a----      13/8/2025  10:55 a. m.         665320 oleaut32.dll
-a----      17/6/2025  10:26 a. m.         117760 olecli32.dll
-a----       28/2/2025  8:24 a. m.         169984 oledlg.dll
-a----      18/5/2025  10:58 a. m.         137728 oleprn.dll
-a----      13/8/2025  10:55 a. m.         152576 olepro32.dll
-a----      18/5/2025  10:57 a. m.          66560 olesvr32.dll
-a----       28/2/2025  8:24 a. m.          89600 olethk32.dll
-a----      18/5/2025  10:57 a. m.         187040 omadmapi.dll
-a----        1/4/2024  3:22 a. m.          33792 OnDemandBrokerClient.dll
-a----       28/2/2025  8:24 a. m.          60928 OnDemandConnRouteHelper.dll
-a----      13/8/2025  10:55 a. m.         306864 OneCoreCommonProxyStub.dll
-a----      13/8/2025  10:55 a. m.        2668792 OneCoreUAPCommonProxyStub.dll
-a----      18/5/2025  10:58 a. m.         143360 OneSettingsClient.dll
-a----      13/8/2025  10:55 a. m.         208896 onex.dll
-a----        1/4/2024  3:22 a. m.          99840 onexui.dll
-a----       28/2/2025  8:24 a. m.        8300816 onnxruntime.dll
-a----      18/5/2025  10:57 a. m.        1543680 OpcServices.dll
-a----        1/4/2024  3:24 a. m.          66560 opencl.dll
-a----      17/6/2025  10:26 a. m.          62464 openfiles.exe
-a----      13/8/2025  10:55 a. m.         835072 opengl32.dll
-a----      18/5/2025  10:58 a. m.         131760 OpenWith.exe
-a----        1/4/2024  3:22 a. m.          44032 OposHost.exe
-a----        1/4/2024  3:22 a. m.         732000 ortcengine.dll
-a----        1/4/2024  3:22 a. m.          22016 osbaseln.dll
-a----        1/4/2024  3:22 a. m.           8192 osuninst.dll
-a----      13/8/2025  10:55 a. m.         103296 p9np.dll
-a----        1/4/2024  3:22 a. m.          36352 PackagedCWALauncher.exe
-a----        1/4/2024  3:22 a. m.          85504 packager.dll
-a----        1/4/2024  3:22 a. m.          12800 panmap.dll
-a----      18/5/2025  10:58 a. m.          59424 PasswordOnWakeSettingFlyout.exe
-a----      13/8/2025  10:55 a. m.          20480 PATHPING.EXE
-a----        1/4/2024  3:22 a. m.          54784 pautoenr.dll
-a----        1/4/2024  3:22 a. m.         709632 PayloadRestrictions.dll
-a----        1/4/2024  3:22 a. m.          13824 PaymentMediatorServiceProxy.dll
-a----      13/8/2025  10:55 a. m.          61952 pcacli.dll
-a----      13/8/2025  10:55 a. m.         311808 pcaui.dll
-a----      13/8/2025  10:55 a. m.         224768 pcaui.exe
-a----        1/4/2024  3:22 a. m.          13824 pcbp.rs
-a----        1/4/2024  3:22 a. m.            150 pcl.sep
-a----      13/8/2025  10:55 a. m.         922504 PCPKsp.dll
-a----      13/8/2025  10:55 a. m.         249344 pcrpf.dll
-a----      13/8/2025  10:55 a. m.          47104 PCShellCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.          23624 pcwum.dll
-a----       14/3/2025  7:58 p. m.         235008 pdh.dll
-a----      17/6/2025  10:26 a. m.         104448 pdhui.dll
-a----       28/2/2025  8:24 a. m.         194560 PeerDist.dll
-a----        8/7/2025  4:26 p. m.         440320 PeerDistSh.dll
-a----        1/4/2024  3:22 a. m.          19456 pegi-pt.rs
-a----        1/4/2024  3:22 a. m.          19456 pegi.rs
-a----       14/3/2025  7:58 p. m.          75776 PeopleAPIs.dll
-a----        1/4/2024  3:22 a. m.          12288 PerceptionSimulation.ProxyStubs.dll
-a----       8/10/2022  7:40 a. m.          75696 perf-MSSQL16.MSSQLSERVER-sqlagtctr.dll
-a----       8/10/2022  7:40 a. m.         128944 perf-MSSQLSERVER-sqlctr16.0.1000.6.dll
-a----        1/4/2024  3:22 a. m.          40960 perfdisk.dll
-a----      17/6/2025  10:26 a. m.          22016 perfhost.exe
-a----       28/2/2025  8:24 a. m.         150016 perfmon.exe
-a----        1/4/2024  3:22 a. m.         145519 perfmon.msc
-a----        1/4/2024  3:22 a. m.          46080 perfnet.dll
-a----        1/4/2024  3:22 a. m.          39424 perfos.dll
-a----        1/4/2024  3:22 a. m.          40448 perfproc.dll
-a----       28/2/2025  8:24 a. m.          52736 perfts.dll
-a----      17/6/2025  10:27 a. m.          46584 pfclient.dll
-a----        1/4/2024  3:22 a. m.         169472 PhoneCallHistoryApis.dll
-a----      13/8/2025  10:55 a. m.         492032 PhoneOm.dll
-a----       14/3/2025  7:58 p. m.          63488 PhonePlatformAbstraction.dll
-a----        8/7/2025  4:26 p. m.         312832 Phoneutil.dll
-a----        1/4/2024  3:22 a. m.           2560 PhoneutilRes.dll
-a----      17/6/2025  10:26 a. m.         523776 PhotoMetadataHandler.dll
-a----      18/5/2025  10:58 a. m.         518656 PhotoScreensaver.scr
-a----       14/3/2025  7:58 p. m.         288768 photowiz.dll
-a----      18/5/2025  10:58 a. m.         111664 PickerHost.exe
-a----      18/5/2025  10:57 a. m.         285184 PickerPlatform.dll
-a----       28/2/2025  8:24 a. m.          40448 pid.dll
-a----      17/6/2025  10:27 a. m.         884152 pidgenx.dll
-a----        1/4/2024  3:22 a. m.          35840 pifmgr.dll
-a----        1/4/2024  3:22 a. m.          52224 PimIndexMaintenanceClient.dll
-a----       28/2/2025  8:24 a. m.         801792 Pimstore.dll
-a----        1/4/2024  3:22 a. m.          19456 PING.EXE
-a----      13/8/2025  10:55 a. m.         249344 PkgMgr.exe
-a----      18/5/2025  10:58 a. m.         249344 pku2u.dll
-a----        8/7/2025  4:26 p. m.        1612800 pla.dll
-a----        1/4/2024  3:22 a. m.          68608 playlistfolder.dll
-a----      18/5/2025  10:58 a. m.         113664 PlaySndSrv.dll
-a----       28/2/2025  8:24 a. m.         265216 PlayToDevice.dll
-a----      18/5/2025  10:58 a. m.         356352 PlayToManager.dll
-a----        1/4/2024  3:22 a. m.         141312 playtomenu.dll
-a----       28/2/2025  8:24 a. m.         235008 PlayToReceiver.dll
-a----        1/4/2024  3:22 a. m.          34304 PlayToStatusProvider.dll
-a----       28/2/2025  8:24 a. m.          60928 pngfilt.dll
-a----      13/8/2025  10:55 a. m.         648728 policymanager.dll
-a----        1/4/2024  3:22 a. m.         281600 polstore.dll
-a----       28/2/2025  8:23 a. m.          76288 popkeycli.dll
-a----       1/8/2025  11:34 p. m.         508928 poqexec.exe
-a----       1/4/2024  12:30 p. m.         516608 PortableDeviceApi.dll
-a----       1/4/2024  12:30 p. m.         113664 PortableDeviceClassExtension.dll
-a----       1/4/2024  12:30 p. m.          60928 PortableDeviceConnectApi.dll
-a----       1/4/2024  12:30 p. m.          64000 PortableDeviceStatus.dll
-a----        1/4/2024  3:22 a. m.         135168 PortableDeviceSyncProvider.dll
-a----       1/4/2024  12:30 p. m.         148992 PortableDeviceTypes.dll
-a----      13/8/2025  10:55 a. m.         184832 PortableDeviceWiaCompat.dll
-a----       28/2/2025  8:24 a. m.          55296 POSyncServices.dll
-a----        1/4/2024  3:22 a. m.          36864 pots.dll
-a----      18/5/2025  10:58 a. m.         236544 powercfg.cpl
-a----      13/8/2025  10:55 a. m.         168448 powercfg.exe
-a----      18/5/2025  10:58 a. m.         144384 powercpl.dll
-a----      18/5/2025  10:58 a. m.         342544 powrprof.dll
-a----      18/5/2025  10:58 a. m.         243712 PresentationHost.exe
-a----        1/4/2024  3:22 a. m.          61440 PresentationHostProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 prevhost.exe
-a----      17/6/2025  10:26 a. m.          14336 prflbmsg.dll
-a----        1/4/2024  3:22 a. m.          15360 print.exe
-a----      13/8/2025  10:55 a. m.         451072 Print.PrintSupport.Source.dll
-a----      13/8/2025  10:55 a. m.          79872 Print.Workflow.Source.dll
-a----      13/8/2025  10:54 a. m.        3389952 PrintConfig.dll
-a----        1/4/2024  3:22 a. m.          59904 PrintPlatformConfig.dll
-a----      18/5/2025  10:58 a. m.         539136 PrintRenderAPIHost.DLL
-a----      13/8/2025  10:55 a. m.         654336 printui.dll
-a----        1/4/2024  3:22 a. m.          62464 printui.exe
-a----      13/8/2025  10:55 a. m.         496640 PrintWorkflowService.dll
-a----      18/5/2025  10:58 a. m.         111104 PrintWSDAHost.dll
-a----        1/4/2024  3:22 a. m.         130560 prncache.dll
-a----      13/8/2025  10:55 a. m.         223744 prnfldr.dll
-a----      13/8/2025  10:55 a. m.         329728 prnntfy.dll
-a----      13/8/2025  10:55 a. m.         196608 prntvpt.dll
-a----      13/8/2025  10:55 a. m.         110072 profapi.dll
-a----        8/7/2025  4:26 p. m.         150368 profext.dll
-a----      13/8/2025  10:55 a. m.         889456 propsys.dll
-a----        1/4/2024  3:22 a. m.          45056 proquota.exe
-a----       28/2/2025  8:24 a. m.         546816 provcore.dll
-a----       14/3/2025  7:58 p. m.          61440 provisioningcommandscsp.dll
-a----       14/3/2025  7:58 p. m.          50176 provlaunch.exe
-a----       14/3/2025  7:58 p. m.          86528 provmigrate.dll
-a----      18/5/2025  10:58 a. m.         285696 provplatformdesktop.dll
-a----       28/2/2025  8:23 a. m.         241664 provthrd.dll
-a----        1/4/2024  3:22 a. m.         118272 ProximityCommon.dll
-a----        1/4/2024  3:22 a. m.          14848 ProximityCommonPal.dll
-a----        1/4/2024  3:22 a. m.          23552 ProximityRtapiPal.dll
-a----       14/3/2025  7:58 p. m.          69120 prvdmofcomp.dll
-a----        8/7/2025  4:26 p. m.          14848 prxyqry.dll
-a----        1/4/2024  3:22 a. m.          18040 psapi.dll
-a----        1/4/2024  3:22 a. m.             51 pscript.sep
-a----        1/4/2024  3:22 a. m.          71584 PSHED.DLL
-a----      18/5/2025  10:58 a. m.         502784 psisdecd.dll
-a----      17/6/2025  10:27 a. m.          92088 psisrndr.ax
-a----        1/4/2024  3:22 a. m.          43008 PSModuleDiscoveryProvider.dll
-a----      13/8/2025  10:55 a. m.         332288 psr.exe
-a----        1/4/2024  3:22 a. m.          14336 pstorec.dll
-a----      13/8/2025  10:55 a. m.         227840 puiapi.dll
-a----        1/4/2024  3:22 a. m.         363520 puiobj.dll
-a----       28/2/2025  8:24 a. m.          61440 pwrshplugin.dll
-a----        1/4/2024  3:22 a. m.          24576 pwrshsip.dll
-a----        1/4/2024  3:22 a. m.         134656 qasf.dll
-a----        1/4/2024  3:22 a. m.         222720 qcap.dll
-a----       28/2/2025  8:24 a. m.         303104 qdv.dll
-a----      18/5/2025  10:57 a. m.         572928 qdvd.dll
-a----        1/4/2024  3:22 a. m.         580096 qedit.dll
-a----        1/4/2024  3:22 a. m.           2560 qedwipes.dll
-a----      18/5/2025  10:57 a. m.        1506304 quartz.dll
-a----      18/5/2025  10:57 a. m.         151480 Query.dll
-a----      18/5/2025  10:58 a. m.         273408 qwave.dll
-a----        1/4/2024  3:22 a. m.          32768 RacEngn.dll
-a----       28/2/2025  8:24 a. m.         134144 racpldlg.dll
-a----        1/4/2024  3:22 a. m.          92672 radardt.dll
-a----       28/2/2025  8:24 a. m.          65024 radarrs.dll
-a----      17/6/2025  10:27 a. m.         295936 RADCUI.dll
-a----        1/4/2024  3:22 a. m.          13312 rasadhlp.dll
-a----      13/8/2025  10:55 a. m.         987648 rasapi32.dll
-a----      18/5/2025  10:58 a. m.          16384 rasautou.exe
-a----        8/7/2025  4:26 p. m.         178176 raschap.dll
-a----        8/7/2025  4:26 p. m.          87040 raschapext.dll
-a----        1/4/2024  3:22 a. m.           1820 rasctrnm.h
-a----        1/4/2024  3:22 a. m.          19968 rasctrs.dll
-a----        1/4/2024  3:22 a. m.          70656 rasdiag.dll
-a----        8/7/2025  4:26 p. m.          19968 rasdial.exe
-a----        8/7/2025  4:26 p. m.         357888 rasdlg.dll
-a----       28/2/2025  8:24 a. m.         116224 raserver.exe
-a----        8/7/2025  4:26 p. m.         287232 rasgcw.dll
-a----      13/8/2025  10:55 a. m.         172544 rasman.dll
-a----      13/8/2025  10:55 a. m.         308224 rasmontr.dll
-a----      13/8/2025  10:55 a. m.          35840 rasphone.exe
-a----        8/7/2025  4:26 p. m.          57344 rasplap.dll
-a----        8/7/2025  4:26 p. m.         297984 rasppp.dll
-a----        8/7/2025  4:26 p. m.         260096 rastapi.dll
-a----      13/8/2025  10:55 a. m.         585728 rastls.dll
-a----      13/8/2025  10:55 a. m.         284672 rastlsext.dll
-a----      13/8/2025  10:55 a. m.        1688464 rdpbase.dll
-a----        8/7/2025  4:26 p. m.         302752 rdpendp.dll
-a----       28/2/2025  8:24 a. m.          49152 RdpSa.exe
-a----        1/4/2024  3:22 a. m.          34816 RdpSaProxy.exe
-a----        1/4/2024  3:22 a. m.           9728 RdpSaPs.dll
-a----        1/4/2024  3:22 a. m.          28672 RdpSaUacHelper.exe
-a----      13/8/2025  10:55 a. m.        2069888 rdpserverbase.dll
-a----      13/8/2025  10:55 a. m.        1417728 rdpsharercom.dll
-a----        1/4/2024  3:22 a. m.         237568 rdpviewerax.dll
-a----        1/4/2024  3:22 a. m.          43008 rdrleakdiag.exe
-a----       28/2/2025  8:24 a. m.          74240 rdvvmtransport.dll
-a----      13/8/2025  10:55 a. m.         650640 ReAgent.dll
-a----      13/8/2025  10:55 a. m.          88064 ReAgentc.exe
-a----        1/4/2024  3:22 a. m.          12800 recover.exe
-a----        8/7/2025  4:26 p. m.          64512 reg.exe
-a----        1/4/2024  3:22 a. m.         207360 regapi.dll
-a----       28/2/2025  8:24 a. m.          43520 RegCtrl.dll
-a----      13/8/2025  10:55 a. m.         538112 regedit.exe
-a----       28/2/2025  8:24 a. m.          10752 regedt32.exe
-a----       28/2/2025  8:24 a. m.          41984 regini.exe
-a----        1/4/2024  3:22 a. m.          24576 Register-CimProvider.exe
-a----      13/8/2025  10:55 a. m.          76288 regsvr32.exe
-a----        8/7/2025  4:26 p. m.          34640 reguwpapi.dll
-a----      13/8/2025  10:55 a. m.          62976 ReInfo.dll
-a----        1/4/2024  3:22 a. m.         123904 rekeywiz.exe
-a----        1/4/2024  3:22 a. m.          48128 relog.exe
-a----      18/5/2025  10:57 a. m.          76560 remoteaudioendpoint.dll
-a----       28/2/2025  8:24 a. m.          95744 remotepg.dll
-a----      13/8/2025  10:55 a. m.          89600 remotesp.tsp
-a----        1/4/2024  3:22 a. m.          61952 RemoveDeviceContextHandler.dll
-a----        1/4/2024  3:22 a. m.          10240 RemoveDeviceElevated.dll
-a----        1/4/2024  3:22 a. m.           6656 rendezvousSession.tlb
-a----        1/4/2024  3:22 a. m.          19456 replace.exe
-a----       1/4/2024  12:30 p. m.         631104 RESAMPLEDMO.DLL
-a----       28/2/2025  8:24 a. m.         111616 resmon.exe
-a----        1/4/2024  3:22 a. m.          57920 ResourcePolicyClient.dll
-a----        1/4/2024  3:22 a. m.            714 RestartManager.mof
-a----        1/4/2024  3:22 a. m.            176 RestartManagerUninstall.mof
-a----      13/8/2025  10:55 a. m.         353792 resutils.dll
-a----       28/2/2025  8:24 a. m.         159744 rgb9rast.dll
-a----        1/4/2024  3:22 a. m.         498688 riched20.dll
-a----        1/4/2024  3:22 a. m.           8704 riched32.dll
-a----      17/6/2025  10:27 a. m.         530432 RMActivate.exe
-a----      17/6/2025  10:27 a. m.         548352 RMActivate_isv.exe
-a----      17/6/2025  10:27 a. m.         470016 RMActivate_ssp.exe
-a----      17/6/2025  10:27 a. m.         471040 RMActivate_ssp_isv.exe
-a----        8/7/2025  4:26 p. m.         151928 rmclient.dll
-a----      18/5/2025  10:58 a. m.          15872 RmClient.exe
-a----        1/4/2024  3:22 a. m.          11768 rnr20.dll
-a----      13/8/2025  10:55 a. m.         184832 Robocopy.exe
-a----       14/3/2025  7:58 p. m.         184440 rometadata.dll
-a----       28/2/2025  8:24 a. m.          19968 ROUTE.EXE
-a----        1/4/2024  3:22 a. m.         157696 rpchttp.dll
-a----        1/4/2024  3:22 a. m.           9216 RpcNs4.dll
-a----      13/8/2025  10:55 a. m.          84992 rpcnsh.dll
-a----       28/2/2025  8:24 a. m.          27136 RpcPing.exe
-a----      13/8/2025  10:55 a. m.         772208 rpcrt4.dll
-a----      13/8/2025  10:55 a. m.          57408 RpcRtRemote.dll
-a----       1/4/2024  12:30 p. m.          41984 rrinstaller.exe
-a----      13/8/2025  10:55 a. m.         203024 rsaenh.dll
-a----        1/4/2024  3:22 a. m.         130048 rshx32.dll
-a----       1/4/2024  12:30 p. m.          43566 rsop.msc
-a----        8/7/2025  4:26 p. m.         201728 RstrtMgr.dll
-a----      13/8/2025  10:55 a. m.         131584 rtffilt.dll
-a----       14/5/2025  6:39 p. m.         268248 RTHDASIO.dll
-a----        8/7/2025  4:26 p. m.         164352 rtm.dll
-a----        1/4/2024  3:22 a. m.         915296 rtmcodecs.dll
-a----      18/5/2025  10:58 a. m.         364544 RTMediaFrame.dll
-a----        1/4/2024  3:22 a. m.          55376 rtmmvrortc.dll
-a----        1/4/2024  3:22 a. m.         980320 rtmpal.dll
-a----        1/4/2024  3:22 a. m.        3860832 rtmpltfm.dll
-a----       28/2/2025  8:24 a. m.          58880 rtutils.dll
-a----      13/8/2025  10:55 a. m.         212312 RTWorkQ.dll
-a----        1/4/2024  3:22 a. m.          18944 runas.exe
-a----      17/6/2025  10:26 a. m.          42496 rundll32.exe
-a----        1/4/2024  3:22 a. m.          25088 RunLegacyCPLElevated.exe
-a----      13/8/2025  10:55 a. m.          96256 runonce.exe
-a----      13/8/2025  10:55 a. m.          74752 samcli.dll
-a----      13/8/2025  10:55 a. m.         105984 samlib.dll
-a----       14/3/2025  7:58 p. m.          10240 sas.dll
-a----      13/8/2025  10:55 a. m.         761344 sbe.dll
-a----       28/2/2025  8:24 a. m.         160768 sbeio.dll
-a----        1/4/2024  3:22 a. m.          66048 sberes.dll
-a----        8/7/2025  4:26 p. m.          66048 sc.exe
-a----        1/4/2024  3:22 a. m.         249856 scansetting.dll
-a----       14/3/2025  7:58 p. m.          69120 SCardDlg.dll
-a----      18/5/2025  10:58 a. m.         259072 scecli.dll
-a----      13/8/2025  10:55 a. m.         452096 scesrv.dll
-a----      13/8/2025  10:55 a. m.         557056 schannel.dll
-a----        1/4/2024  3:22 a. m.          18432 schedcli.dll
-a----      17/6/2025  10:26 a. m.         230912 schtasks.exe
-a----       28/2/2025  8:24 a. m.         256512 scksp.dll
-a----        1/4/2024  3:22 a. m.          73216 scripto.dll
-a----        1/4/2024  3:22 a. m.          34304 scrnsave.scr
-a----      13/8/2025  10:55 a. m.         197120 scrobj.dll
-a----       1/4/2024  12:30 p. m.         471552 scrptadm.dll
-a----      13/8/2025  10:55 a. m.         175616 scrrun.dll
-a----      13/8/2025  10:55 a. m.         226304 sdbinst.exe
-a----       28/2/2025  8:24 a. m.          64512 sdchange.exe
-a----        8/7/2025  4:26 p. m.         243712 sdiageng.dll
-a----        1/4/2024  3:22 a. m.          43520 sdiagnhost.exe
-a----        1/4/2024  3:22 a. m.         151552 sdiagprv.dll
-a----       14/3/2025  7:58 p. m.         444928 sdohlp.dll
-a----      13/8/2025  10:55 a. m.         331264 Search.ProtocolHandler.MAPI2.dll
-a----      13/8/2025  10:55 a. m.         408064 SearchFilterHost.exe
-a----      13/8/2025  10:55 a. m.         480768 SearchFolder.dll
-a----      13/8/2025  10:55 a. m.         815616 SearchIndexer.exe
-a----      13/8/2025  10:55 a. m.         680960 SearchIndexerCore.dll
-a----      13/8/2025  10:55 a. m.         545792 SearchProtocolHost.exe
-a----       28/2/2025  8:24 a. m.          38912 SecEdit.exe
-a----      13/8/2025  10:55 a. m.         529504 sechost.dll
-a----      17/6/2025  10:27 a. m.         342016 secproc.dll
-a----        8/7/2025  4:26 p. m.         339968 secproc_isv.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp_isv.dll
-a----        1/4/2024  3:22 a. m.          20992 secur32.dll
-a----        1/4/2024  3:22 a. m.           5120 security.dll
-a----        1/4/2024  3:22 a. m.           5783 SecurityAndMaintenance.png
-a----        1/4/2024  3:22 a. m.           2613 SecurityAndMaintenance_Alert.png
-a----        1/4/2024  3:22 a. m.           6873 SecurityAndMaintenance_Error.png
-a----       28/2/2025  8:24 a. m.          26312 SecurityCenterBrokerPS.dll
-a----       14/3/2025  7:58 p. m.          19968 SEMgrPS.dll
-a----      13/8/2025  10:55 a. m.         185856 sendmail.dll
-a----        1/4/2024  3:22 a. m.          11776 SensApi.dll
-a----        8/7/2025  4:26 p. m.         321024 SensorsApi.dll
-a----        1/4/2024  3:22 a. m.           2560 SensorsCpl.dll
-a----       14/3/2025  7:58 p. m.          92080 SensorsNativeApi.dll
-a----      13/8/2025  10:55 a. m.         270704 SensorsNativeApi.V2.dll
-a----      13/8/2025  10:55 a. m.         184472 SensorsUtilsV2.dll
-a----        1/4/2024  3:22 a. m.          16384 serialui.dll
-a----        1/4/2024  3:22 a. m.          92746 services.msc
-a----      13/8/2025  10:55 a. m.         749504 ServicingCommon.dll
-a----       28/2/2025  8:24 a. m.          19456 serwvdrv.dll
-a----      13/8/2025  10:55 a. m.         511488 SessEnv.dll
-a----        6/8/2023  8:58 p. m.         528160 SET2D35.tmp
-a----      18/5/2025  10:58 a. m.         113664 sethc.exe
-a----      17/6/2025  10:27 a. m.          34304 SettingSyncDownloadHelper.dll
-a----      17/6/2025  10:27 a. m.          26624 setup16.exe
-a----      13/8/2025  10:55 a. m.        4551960 setupapi.dll
-a----        8/7/2025  4:26 p. m.         144808 setupcl.dll
-a----      13/8/2025  10:55 a. m.         130048 setupcln.dll
-a----      13/8/2025  10:55 a. m.         228864 setupugc.exe
-a----        1/4/2024  3:22 a. m.          48128 setx.exe
-a----        1/4/2024  3:22 a. m.          12280 sfc.dll
-a----      13/8/2025  10:55 a. m.          70144 sfc.exe
-a----        1/4/2024  3:22 a. m.          21176 sfc_os.dll
-a----        8/7/2025  4:26 p. m.         117248 shacct.dll
-a----        8/7/2025  4:26 p. m.          64512 shacctprofile.dll
-a----      13/8/2025  10:55 a. m.         596992 ShareHost.dll
-a----      13/8/2025  10:55 a. m.         837288 SHCore.dll
-a----      13/8/2025  10:55 a. m.         512000 shdocvw.dll
-a----      13/8/2025  10:55 a. m.        6484176 shell32.dll
-a----      13/8/2025  10:55 a. m.         507392 ShellCommonCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.         108032 shellstyle.dll
-a----        1/4/2024  3:22 a. m.           9216 shfolder.dll
-a----        1/4/2024  3:22 a. m.          24064 shgina.dll
-a----        1/4/2024  3:22 a. m.          16740 ShiftJIS.uce
-a----       28/2/2025  8:24 a. m.           6144 shimeng.dll
-a----       28/2/2025  8:24 a. m.          30208 shimgvw.dll
-a----      13/8/2025  10:55 a. m.         342456 shlwapi.dll
-a----        1/4/2024  3:22 a. m.          18944 shpafact.dll
-a----      17/6/2025  10:27 a. m.          47616 shrpubw.exe
-a----        1/4/2024  3:22 a. m.         115712 shsetup.dll
-a----      13/8/2025  10:55 a. m.         227328 shsvcs.dll
-a----        1/4/2024  3:22 a. m.          22016 shunimpl.dll
-a----        1/4/2024  3:22 a. m.          24064 shutdown.exe
-a----        1/4/2024  3:22 a. m.          25600 shutdownext.dll
-a----      17/6/2025  10:27 a. m.         450048 shwebsvc.dll
-a----       28/2/2025  8:24 a. m.          43008 signdrv.dll
-a----        8/7/2025  4:26 p. m.         145920 SimAuth.dll
-a----        8/7/2025  4:26 p. m.          99840 SimCfg.dll
-a----        1/4/2024  3:22 a. m.           8192 simpdata.tlb
-a----       28/2/2025  8:24 a. m.         169376 slc.dll
-a----        8/7/2025  4:26 p. m.          21504 slcext.dll
-a----        1/4/2024  3:22 a. m.         145712 slmgr.vbs
-a----        1/4/2024  3:22 a. m.          81920 slwga.dll
-a----      13/8/2025  10:55 a. m.         671232 SmartcardCredentialProvider.dll
-a----        8/7/2025  4:26 p. m.        4009376 smartscreen.dll
-a----        8/7/2025  4:26 p. m.          63488 smartscreenps.dll
-a----        1/4/2024  3:22 a. m.          89088 SMBHelperClass.dll
-a----      13/8/2025  10:55 a. m.          53144 smphost.dll
-a----       28/2/2025  8:24 a. m.         245424 SndVol.exe
-a----        8/7/2025  4:26 p. m.         222720 SndVolSSO.dll
-a----       28/2/2025  8:24 a. m.          26112 snmpapi.dll
-a----        1/4/2024  3:22 a. m.          93184 socialapis.dll
-a----      13/8/2025  10:55 a. m.         192512 softkbd.dll
-a----        1/4/2024  3:22 a. m.          10752 softpub.dll
-a----        1/4/2024  3:22 a. m.          24064 sort.exe
-a----        1/4/2024  3:22 a. m.          41472 SortServer2003Compat.dll
-a----        1/4/2024  3:22 a. m.          44544 SortWindows61.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows62.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows63.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows64.dll
-a----        1/4/2024  3:22 a. m.          56320 SortWindows6Compat.dll
-a----      18/5/2025  10:57 a. m.         142848 SpatialAudioLicenseSrv.exe
-a----      17/6/2025  10:27 a. m.          95744 spbcd.dll
-a----       28/2/2025  8:24 a. m.          92672 spfileq.dll
-a----        1/4/2024  3:22 a. m.          84480 spinf.dll
-a----        1/4/2024  3:22 a. m.           9728 spnet.dll
-a----        8/7/2025  4:26 p. m.          77312 spopk.dll
-a----       28/2/2025  8:24 a. m.         220160 spp.dll
-a----      13/8/2025  10:55 a. m.         112640 sppc.dll
-a----        8/7/2025  4:26 p. m.         614400 sppcext.dll
-a----      17/6/2025  10:27 a. m.         328704 sppcomapi.dll
-a----        8/7/2025  4:26 p. m.         132096 sppwmi.dll
-a----        1/4/2024  3:22 a. m.          12800 spwinsat.dll
-a----      18/5/2025  10:58 a. m.         430000 spwizeng.dll
-a----       28/2/2025  8:24 a. m.          11776 spwmp.dll
-a----       8/10/2022  6:33 a. m.          26289 SQLServerManager16.msc
-a----      18/5/2025  10:58 a. m.         691712 sqlsrv32.dll
-a----        1/4/2024  3:22 a. m.          94208 sqlsrv32.rll
-a----        1/4/2024  3:22 a. m.         188768 sqlunirl.dll
-a----        1/4/2024  3:22 a. m.          17760 sqlwid.dll
-a----        1/4/2024  3:22 a. m.          43872 sqlwoa.dll
-a----       28/2/2025  8:24 a. m.          44888 sqmapi.dll
-a----      13/8/2025  10:54 a. m.         254976 srchadmin.dll
-a----      17/6/2025  10:27 a. m.          61952 srclient.dll
-a----        1/4/2024  3:22 a. m.          16384 srdelayed.exe
-a----       1/4/2024  12:30 p. m.         279040 srm.dll
-a----       1/4/2024  12:30 p. m.         936448 srmclient.dll
-a----       1/4/2024  12:30 p. m.          90112 srmlib.dll
-a----        1/4/2024  3:22 a. m.          11292 srms-apr-v.dat
-a----        1/4/2024  3:22 a. m.          19485 srms-apr.dat
-a----       28/2/2025  8:24 a. m.         480768 srmscan.dll
-a----       1/4/2024  12:30 p. m.         131584 srmshell.dll
-a----       14/3/2025  7:57 p. m.         201728 srmstormod.dll
-a----       1/4/2024  12:30 p. m.          69632 srmtrace.dll
-a----       1/4/2024  12:30 p. m.          15360 srm_ps.dll
-a----      17/6/2025  10:26 a. m.         156672 srpapi.dll
-a----       1/4/2024  12:30 p. m.          33280 SrpUxNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          50176 srumapi.dll
-a----      13/8/2025  10:55 a. m.         274432 srumsvc.dll
-a----        1/4/2024  3:22 a. m.          82112 srvcli.dll
-a----       28/2/2025  8:24 a. m.          39424 sscore.dll
-a----      17/6/2025  10:26 a. m.         101888 ssdm.dll
-a----      13/8/2025  10:55 a. m.          49152 ssdpapi.dll
-a----        8/7/2025  4:26 p. m.         166896 sspicli.dll
-a----      17/6/2025  10:26 a. m.         119224 SSShim.dll
-a----        1/4/2024  3:22 a. m.          67072 sstpcfg.dll
-a----        1/4/2024  3:22 a. m.          22016 Startupscan.dll
-a----      13/8/2025  10:55 a. m.         679744 StateRepository.Core.dll
-a----        1/4/2024  3:22 a. m.          54784 stclient.dll
-a----        1/4/2024  3:22 a. m.          18432 stdole2.tlb
-a----        1/4/2024  3:22 a. m.           7168 stdole32.tlb
-a----      18/5/2025  10:58 a. m.         252928 sti.dll
-a----      13/8/2025  10:55 a. m.         340480 stobject.dll
-a----        1/4/2024  3:22 a. m.           8960 storage.dll
-a----        1/4/2024  3:22 a. m.          88576 StorageContextHandler.dll
-a----      13/8/2025  10:55 a. m.        2103296 storagewmi.dll
-a----        1/4/2024  3:22 a. m.          22016 storagewmi_passthru.dll
-a----      17/6/2025  10:27 a. m.         143360 stordiag.exe
-a----       28/2/2025  8:24 a. m.          58368 Storprop.dll
-a----      13/8/2025  10:55 a. m.         620352 StructuredQuery.dll
-a----        1/4/2024  3:22 a. m.          93702 SubRange.uce
-a----        1/4/2024  3:22 a. m.          15360 subst.exe
-a----      18/5/2025  10:58 a. m.         140800 sud.dll
-a----       28/2/2025  8:24 a. m.         936368 sudo.exe
-a----      17/6/2025  10:27 a. m.          53320 svchost.exe
-a----       28/2/2025  8:24 a. m.          28672 sxproxy.dll
-a----        1/4/2024  3:22 a. m.         533136 sxs.dll
-a----       28/2/2025  8:24 a. m.          20480 sxshared.dll
-a----        1/4/2024  3:22 a. m.          28672 sxsstore.dll
-a----        1/4/2024  3:22 a. m.          33792 sxstrace.exe
-a----      18/5/2025  10:58 a. m.         407552 SyncCenter.dll
-a----      31/3/2024  12:44 p. m.         494080 SyncController.dll
-a----        1/4/2024  3:22 a. m.          40960 SyncHost.exe
-a----        1/4/2024  3:22 a. m.          13312 SyncHostps.dll
-a----        1/4/2024  3:22 a. m.         356864 SyncInfrastructure.dll
-a----        1/4/2024  3:22 a. m.          17920 SyncInfrastructureps.dll
-a----      31/3/2024  12:47 p. m.          52224 SyncProxy.dll
-a----        1/4/2024  3:22 a. m.          64000 Syncreg.dll
-a----      17/6/2025  10:26 a. m.           2560 SyncRes.dll
-a----      13/8/2025  10:55 a. m.         308224 SyncSettings.dll
-a----       28/2/2025  8:24 a. m.         312320 syncutil.dll
-a----        8/7/2025  4:26 p. m.         121344 sysdm.cpl
-a----      13/8/2025  10:55 a. m.         402432 sysmon.ocx
-a----        1/4/2024  3:22 a. m.           3317 sysprint.sep
-a----        1/4/2024  3:22 a. m.           3666 sysprtj.sep
-a----        1/4/2024  3:22 a. m.          28672 syssetup.dll
-a----      18/5/2025  10:58 a. m.          88576 systemcpl.dll
-a----        1/4/2024  3:22 a. m.          25600 SystemEventsBrokerClient.dll
-a----      17/6/2025  10:27 a. m.          84992 systeminfo.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesAdvanced.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesComputerName.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesDataExecutionPrevention.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesHardware.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesPerformance.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesProtection.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesRemote.exe
-a----      13/8/2025  10:55 a. m.         932248 SystemSettings.DataModel.dll
-a----        1/4/2024  3:22 a. m.          46592 SystemSupportInfo.dll
-a----      18/5/2025  10:57 a. m.          75264 SystemUWPLauncher.exe
-a----        1/4/2024  3:22 a. m.          10240 systray.exe
-a----        1/4/2024  3:22 a. m.         141824 t2embed.dll
-a----        1/4/2024  3:22 a. m.          53760 takeown.exe
-a----      13/8/2025  10:55 a. m.         866304 tapi3.dll
-a----      13/8/2025  10:55 a. m.         202240 tapi32.dll
-a----        1/4/2024  3:22 a. m.          62896 TapiMigPlugin.dll
-a----      17/6/2025  10:27 a. m.          10752 tapiperf.dll
-a----      13/8/2025  10:55 a. m.         276992 tapisrv.dll
-a----        1/4/2024  3:22 a. m.          10240 TapiSysprep.dll
-a----      17/6/2025  10:27 a. m.           2560 tapiui.dll
-a----        1/4/2024  3:22 a. m.          13312 TapiUnattend.exe
-a----      13/8/2025  10:54 a. m.          47104 tar.exe
-a----       28/2/2025  8:24 a. m.         294912 TaskApis.dll
-a----      17/6/2025  10:27 a. m.         355328 taskcomp.dll
-a----        1/4/2024  3:22 a. m.          76288 taskkill.exe
-a----        1/4/2024  3:22 a. m.          82432 tasklist.exe
-a----      13/8/2025  10:55 a. m.         764928 TaskManagerDataLayer.dll
-a----      13/8/2025  10:55 a. m.        4542104 Taskmgr.exe
-a----       28/2/2025  8:24 a. m.         531016 taskschd.dll
-a----        1/4/2024  3:22 a. m.         145059 taskschd.msc
-a----        1/4/2024  3:22 a. m.          33280 TaskSchdPS.dll
-a----      18/5/2025  10:58 a. m.          61440 tbauth.dll
-a----      13/8/2025  10:55 a. m.          78088 tbs.dll
-a----        1/4/2024  3:22 a. m.          14848 tcmsetup.exe
-a----      18/5/2025  10:58 a. m.           1760 tcpbidi.xml
-a----      13/8/2025  10:55 a. m.         246784 tcpipcfg.dll
-a----        1/4/2024  3:22 a. m.          32768 tcpmib.dll
-a----      13/8/2025  10:55 a. m.         114176 tcpmonui.dll
-a----       28/2/2025  8:24 a. m.          10752 TCPSVCS.EXE
-a----        1/4/2024  3:22 a. m.          75776 tdc.ocx
-a----       28/2/2025  8:23 a. m.         359424 tdh.dll
-a----      13/8/2025  10:55 a. m.         508416 tdhres.dll
-a----        1/4/2024  2:21 a. m.         261248 TEEManagement.dll
-a----      17/6/2025  10:27 a. m.         107520 telephon.cpl
-a----       28/2/2025  8:24 a. m.          82432 TempSignedLicenseExchangeTask.dll
-a----        8/7/2025  4:27 p. m.          86944 TenantRestrictionsPlugin.dll
-a----        1/4/2024  3:22 a. m.         367616 termmgr.dll
-a----      18/5/2025  10:57 a. m.          68608 tetheringclient.dll
-a----      13/8/2025  10:55 a. m.        1086776 TextInputFramework.dll
-a----      13/8/2025  10:55 a. m.         445952 TextInputMethodFormatter.dll
-a----      17/6/2025  10:26 a. m.         675664 TextShaping.dll
-a----      17/6/2025  10:27 a. m.         427520 themecpl.dll
-a----      13/8/2025  10:55 a. m.         430080 themeui.dll
-a----        1/4/2024  3:22 a. m.          58368 threadpoolwinrt.dll
-a----      18/5/2025  10:58 a. m.         332728 thumbcache.dll
-a----        1/4/2024  3:22 a. m.          51200 ThumbnailExtractionHost.exe
-a----      13/8/2025  10:55 a. m.         503296 TileDataRepository.dll
-a----      17/6/2025  10:27 a. m.         182272 timedate.cpl
-a----        1/4/2024  3:22 a. m.           9728 TimeDateMUICallback.dll
-a----        1/4/2024  3:22 a. m.          26112 timeout.exe
-a----      17/6/2025  10:27 a. m.          33792 tlscsp.dll
-a----        1/4/2024  3:22 a. m.          41984 tokenbinding.dll
-a----        8/7/2025  4:26 p. m.        1272320 TokenBroker.dll
-a----       28/2/2025  8:24 a. m.          41472 TokenBrokerCookies.exe
-a----      17/6/2025  10:27 a. m.          60416 TokenBrokerUI.dll
-a----        1/4/2024  3:22 a. m.         144862 tpm.msc
-a----      13/8/2025  10:55 a. m.           3584 TpmCertResources.dll
-a----        1/4/2024  3:22 a. m.          42496 tpmcompc.dll
-a----      13/8/2025  10:55 a. m.        1295360 TpmCoreProvisioning.dll
-a----        1/4/2024  3:22 a. m.          61952 TpmInit.exe
-a----      13/8/2025  10:55 a. m.         324096 TpmTool.exe
-a----      13/8/2025  10:55 a. m.        2916864 tquery.dll
-a----       28/2/2025  8:24 a. m.         363008 tracerpt.exe
-a----       28/2/2025  8:24 a. m.          15360 TRACERT.EXE
-a----        1/4/2024  3:22 a. m.          36352 traffic.dll
-a----        1/4/2024  3:22 a. m.          17920 tree.com
-a----        1/4/2024  3:22 a. m.          94720 TrustedSignalCredProv.dll
-a----        1/4/2024  3:22 a. m.          16384 tsbyuv.dll
-a----        8/7/2025  4:26 p. m.          56320 tsgqec.dll
-a----        1/4/2024  3:22 a. m.         368880 tsmf.dll
-a----        8/7/2025  4:26 p. m.         119296 TSpkg.dll
-a----        1/4/2024  3:22 a. m.          58368 TSTheme.exe
-a----      17/6/2025  10:27 a. m.         937472 TSWorkspace.dll
-a----      18/5/2025  10:58 a. m.         249424 ttdinject.exe
-a----      18/5/2025  10:58 a. m.          42800 ttdloader.dll
-a----      18/5/2025  10:58 a. m.          55728 ttdplm.dll
-a----      18/5/2025  10:58 a. m.         699816 ttdrecord.dll
-a----      18/5/2025  10:58 a. m.        1195656 ttdrecordcpu.dll
-a----        8/7/2025  4:26 p. m.         271360 TtlsAuth.dll
-a----        8/7/2025  4:26 p. m.         144896 TtlsCfg.dll
-a----       28/2/2025  8:23 a. m.         133632 TtlsExt.dll
-a----      18/5/2025  10:58 a. m.         113040 tttracer.exe
-a----       28/2/2025  8:24 a. m.          48128 tvratings.dll
-a----      13/8/2025  10:55 a. m.         194560 twext.dll
-a----      13/8/2025  10:55 a. m.        1943072 twinapi.appcore.dll
-a----        8/7/2025  4:26 p. m.         589824 twinapi.dll
-a----      13/8/2025  10:55 a. m.         670720 twinui.appcore.dll
-a----      13/8/2025  10:55 a. m.        4358656 twinui.dll
-a----       28/2/2025  8:24 a. m.          97280 txflog.dll
-a----        1/4/2024  3:22 a. m.          12288 txfw32.dll
-a----        1/4/2024  3:22 a. m.           8960 typelib.dll
-a----       28/2/2025  8:24 a. m.          50688 typeperf.exe
-a----        8/7/2025  4:26 p. m.         154112 tzautoupdate.dll
-a----       14/3/2025  7:58 p. m.           2560 tzres.dll
-a----        1/4/2024  3:22 a. m.          33792 tzutil.exe
-a----      13/8/2025  10:55 a. m.        1114152 ucrtbase.dll
-a----        1/4/2024  3:22 a. m.         729000 ucrtbase_clr0400.dll
-a----      13/8/2025  10:55 a. m.          59392 udhisapi.dll
-a----        1/4/2024  3:22 a. m.           3420 UevCustomActionTypes.tlb
-a----       28/2/2025  8:23 a. m.          96768 uexfat.dll
-a----       28/2/2025  8:23 a. m.         124416 ufat.dll
-a----      13/8/2025  10:55 a. m.         759808 UiaManager.dll
-a----        1/4/2024  3:22 a. m.         237568 UIAnimation.dll
-a----      13/8/2025  10:55 a. m.        3429376 UIAutomationCore.dll
-a----        1/4/2024  3:22 a. m.          34816 uicom.dll
-a----      17/6/2025  10:27 a. m.          10240 UIManagerBrokerps.dll
-a----      13/8/2025  10:55 a. m.         394752 uireng.dll
-a----        1/4/2024  3:22 a. m.        3474944 UIRibbon.dll
-a----        1/4/2024  3:22 a. m.         154032 ulib.dll
-a----        1/4/2024  3:22 a. m.          17408 umdmxfrm.dll
-a----       28/2/2025  8:24 a. m.          51608 umpdc.dll
-a----      18/5/2025  10:57 a. m.          84992 unenrollhook.dll
-a----       28/2/2025  8:24 a. m.         256512 unimdm.tsp
-a----        1/4/2024  3:22 a. m.          63488 unimdmat.dll
-a----       28/2/2025  8:24 a. m.          18432 uniplat.dll
-a----      18/5/2025  10:58 a. m.         931840 Unistore.dll
-a----       28/2/2025  8:24 a. m.          50688 unlodctr.exe
-a----       28/2/2025  8:24 a. m.         204800 unregmp2.exe
-a----        1/4/2024  3:22 a. m.         553472 untfs.dll
-a----      17/6/2025  10:26 a. m.         431560 UpdateCompression.dll
-a----      13/8/2025  10:55 a. m.         354816 upnp.dll
-a----      13/8/2025  10:55 a. m.          36352 upnpcont.exe
-a----      13/8/2025  10:55 a. m.         385536 upnphost.dll
-a----      13/8/2025  10:55 a. m.        1169408 uReFS.dll
-a----       28/2/2025  8:24 a. m.         453120 uReFSv1.dll
-a----        1/4/2024  3:22 a. m.          25088 ureg.dll
-a----        1/4/2024  3:22 a. m.         310784 url.dll
-a----      13/8/2025  10:55 a. m.        1706496 urlmon.dll
-a----        8/7/2025  4:26 p. m.          93696 usbceip.dll
-a----       28/2/2025  8:24 a. m.          12288 usbperf.dll
-a----        1/4/2024  3:22 a. m.          76800 usbui.dll
-a----      17/6/2025  10:27 a. m.           4608 user.exe
-a----      13/8/2025  10:55 a. m.        1850656 user32.dll
-a----        1/4/2024  3:22 a. m.          44320 UserAccountBroker.exe
-a----      13/8/2025  10:55 a. m.         127488 UserAccountControlSettings.dll
-a----      18/5/2025  10:58 a. m.         123904 UserAccountControlSettings.exe
-a----      13/8/2025  10:55 a. m.         171520 useractivitybroker.dll
-a----      13/8/2025  10:55 a. m.         607232 usercpl.dll
-a----       28/2/2025  8:24 a. m.           8192 UserDataAccessRes.dll
-a----       28/2/2025  8:24 a. m.         281600 UserDataAccountApis.dll
-a----       28/2/2025  8:24 a. m.          37376 UserDataLanguageUtil.dll
-a----       28/2/2025  8:24 a. m.          52736 UserDataPlatformHelperUtil.dll
-a----      18/5/2025  10:58 a. m.          97280 UserDataTimeUtil.dll
-a----       28/2/2025  8:24 a. m.          37888 UserDataTypeHelperUtil.dll
-a----      17/6/2025  10:27 a. m.         152576 UserDeviceRegistration.dll
-a----      17/6/2025  10:27 a. m.         262144 UserDeviceRegistration.Ngc.dll
-a----       28/2/2025  8:24 a. m.         121440 userenv.dll
-a----        8/7/2025  4:26 p. m.         110080 userinit.exe
-a----        1/4/2024  3:22 a. m.          37376 userinitext.dll
-a----      18/5/2025  10:57 a. m.          64000 UserLanguageProfileCallback.dll
-a----       28/2/2025  8:24 a. m.          63080 usermgrcli.dll
-a----      18/5/2025  10:57 a. m.         257024 UserMgrProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 usk.rs
-a----      13/8/2025  10:55 a. m.          98304 usoapi.dll
-a----        1/4/2024  3:22 a. m.          78336 usp10.dll
-a----        1/4/2024  3:22 a. m.          41472 ustprov.dll
-a----       28/2/2025  8:24 a. m.          31664 utcapi.dll
-a----        1/4/2024  3:22 a. m.          42824 utildll.dll
-a----      13/8/2025  10:55 a. m.         279040 Utilman.exe
-a----        1/4/2024  3:22 a. m.         143360 uudf.dll
-a----      13/8/2025  10:55 a. m.         116224 UXInit.dll
-a----       28/2/2025  8:24 a. m.         122296 uxlib.dll
-a----       28/2/2025  8:24 a. m.          12744 uxlibres.dll
-a----      13/8/2025  10:55 a. m.         518144 uxtheme.dll
-a----       14/3/2025  7:58 p. m.         261120 Vault.dll
-a----       28/2/2025  8:23 a. m.         218624 vaultcli.dll
-a----        1/4/2024  3:22 a. m.          30749 vbajet32.dll
-a----        1/4/2024  3:22 a. m.         162736 VBICodec.ax
-a----        1/4/2024  3:22 a. m.          51616 vbisurf.ax
-a----      13/8/2025  10:55 a. m.         569856 vbscript.dll
-a----       11/6/2025  5:25 a. m.         383616 vcamp140.dll
-a----      20/10/2024  3:58 p. m.         762424 vcamp140d.dll
-a----       28/2/2025  8:24 a. m.         147968 VCardParser.dll
-a----       26/7/2012  6:08 p. m.         251864 vccorlib110.dll
-a----       5/10/2013  1:38 a. m.         247984 vccorlib120.dll
-a----       11/6/2025  5:25 a. m.         287360 vccorlib140.dll
-a----      20/10/2024  3:58 p. m.        1278520 vccorlib140d.dll
-a----       11/6/2025  5:25 a. m.         163488 vcomp140.dll
-a----      20/10/2024  3:58 p. m.         171576 vcomp140d.dll
-a----       11/6/2025  5:25 a. m.          91216 vcruntime140.dll
-a----      20/10/2024  3:58 p. m.         116280 vcruntime140d.dll
-a----        1/4/2024  3:22 a. m.          79776 vcruntime140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          36000 vcruntime140_threads.dll
-a----        1/4/2024  3:22 a. m.          18432 vdmdbg.dll
-a----       28/2/2025  8:23 a. m.          36864 vds_ps.dll
-a----        1/4/2024  3:22 a. m.          12288 verclsid.exe
-a----       28/2/2025  8:24 a. m.         352704 verifier.dll
-a----        1/4/2024  3:22 a. m.         159232 verifiergui.exe
-a----        1/4/2024  3:22 a. m.          28976 version.dll
-a----       28/2/2025  8:24 a. m.          60416 vfwwdm32.dll
-a----        1/4/2024  3:22 a. m.          41792 vidcap.ax
-a----        8/7/2025  4:26 p. m.         104840 VIDRESZR.DLL
-a----       28/2/2025  8:24 a. m.          63792 virtdisk.dll
-a----      17/6/2025  10:26 a. m.          94208 VirtualSurroundApo.dll
-a----        1/4/2024  3:22 a. m.          79360 VoiceActivationManager.dll
-a----      17/6/2025  10:27 a. m.         161792 VoipRT.dll
-a----        1/4/2024  3:22 a. m.          44544 vpnikeapi.dll
-a----      18/5/2025  10:58 a. m.          11264 VscMgrPS.dll
-a----       14/3/2025  7:58 p. m.        1191424 vssapi.dll
-a----       28/2/2025  8:24 a. m.          60416 vsstrace.dll
-a----        1/4/2024  3:22 a. m.          24576 vss_ps.dll
-a----        1/4/2024  6:56 p. m.        1305104 vulkan-1-999-0-0-0.dll
-a----       17/6/2025  4:11 p. m.        1240024 vulkan-1.dll
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo-1-999-0-0-0.exe
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo.exe
-a----      17/6/2025  10:27 a. m.         222720 w32tm.exe
-a----        1/4/2024  3:22 a. m.          29184 w32topl.dll
-a----        1/4/2024  3:22 a. m.          61440 WABSyncProvider.dll
-a----        1/4/2024  3:22 a. m.          33792 waitfor.exe
-a----        8/7/2025  4:26 p. m.          33792 WalletBackgroundServiceProxy.dll
-a----        1/4/2024  3:22 a. m.          32256 WalletProxy.dll
-a----       28/2/2025  8:24 a. m.         227840 wavemsp.dll
-a----        1/4/2024  3:22 a. m.         399360 wbemcomn.dll
-a----      18/5/2025  10:58 a. m.         133632 wcmapi.dll
-a----       28/2/2025  8:24 a. m.         117248 WcnApi.dll
-a----      13/8/2025  10:55 a. m.         302080 wcnwiz.dll
-a----        8/7/2025  4:26 p. m.         664576 wdc.dll
-a----      13/8/2025  10:55 a. m.          84480 wdi.dll
-a----      13/8/2025  10:55 a. m.         261120 wdigest.dll
-a----       28/2/2025  8:23 a. m.         223232 wdmaud.drv
-a----        1/4/2024  3:22 a. m.         213296 wdscore.dll
-a----        1/4/2024  3:22 a. m.           4608 WEB.rs
-a----      13/8/2025  10:55 a. m.        1568768 webauthn.dll
-a----      18/5/2025  10:58 a. m.         837120 WebcamUi.dll
-a----        1/4/2024  3:22 a. m.         240640 webcheck.dll
-a----        1/4/2024  3:22 a. m.         194048 WebClnt.dll
-a----      13/8/2025  10:55 a. m.         599656 webio.dll
-a----        8/7/2025  4:26 p. m.         874496 webplatstorageserver.dll
-a----      13/8/2025  10:55 a. m.        1033064 webservices.dll
-a----      18/5/2025  10:58 a. m.          38400 Websocket.dll
-a----        1/4/2024  3:22 a. m.          59904 wecapi.dll
-a----        1/4/2024  3:22 a. m.          84992 wecutil.exe
-a----      13/8/2025  10:55 a. m.         832112 wer.dll
-a----      13/8/2025  10:55 a. m.          41984 werdiagcontroller.dll
-a----      13/8/2025  10:55 a. m.          27904 WerEnc.dll
-a----      13/8/2025  10:55 a. m.         188000 weretw.dll
-a----      13/8/2025  10:55 a. m.         548768 WerFault.exe
-a----      13/8/2025  10:55 a. m.         175160 WerFaultSecure.exe
-a----      13/8/2025  10:55 a. m.         250240 wermgr.exe
-a----       28/2/2025  8:24 a. m.         196096 werui.dll
-a----      18/5/2025  10:57 a. m.         261424 wevtapi.dll
-a----       28/2/2025  8:24 a. m.          81920 wevtfwd.dll
-a----       28/2/2025  8:23 a. m.         205824 wevtutil.exe
-a----      13/8/2025  10:55 a. m.         142336 wextract.exe
-a----        1/4/2024  3:22 a. m.         115109 WF.msc
-a----       28/2/2025  8:24 a. m.          23040 wfapigp.dll
-a----       28/2/2025  8:24 a. m.          35328 wfdprov.dll
-a----       28/2/2025  8:24 a. m.          69632 WfHC.dll
-a----        1/4/2024  3:22 a. m.          34304 where.exe
-a----       28/2/2025  8:23 a. m.          37752 whhelper.dll
-a----       28/2/2025  8:24 a. m.          64000 whoami.exe
-a----       28/2/2025  8:24 a. m.          84992 wiaacmgr.exe
-a----       28/2/2025  8:24 a. m.         701952 wiaaut.dll
-a----        1/4/2024  3:22 a. m.         166912 wiadefui.dll
-a----        1/4/2024  3:22 a. m.         150528 wiadss.dll
-a----        1/4/2024  3:22 a. m.          90624 wiascanprofiles.dll
-a----       28/2/2025  8:24 a. m.          69120 wiashext.dll
-a----       28/2/2025  8:24 a. m.          15360 wiatrace.dll
-a----      18/5/2025  10:58 a. m.         327168 WiFiDisplay.dll
-a----        1/4/2024  3:22 a. m.           2428 WimBootCompress.ini
-a----      13/8/2025  10:55 a. m.         682880 wimgapi.dll
-a----      13/8/2025  10:55 a. m.         105896 win32u.dll
-a----      13/8/2025  10:55 a. m.         193536 winbio.dll
-a----      17/6/2025  10:27 a. m.          68096 winbioext.dll
-a----      18/5/2025  10:57 a. m.         186576 winbrand.dll
-a----      18/5/2025  10:57 a. m.         319488 wincorlib.dll
-a----      18/5/2025  10:57 a. m.          59904 wincredprovider.dll
-a----        8/7/2025  4:26 p. m.         200704 wincredui.dll
-a----      18/5/2025  10:57 a. m.        1290832 WindowManagementAPI.dll
-a----      18/5/2025  10:57 a. m.         607232 Windows.AccountsControl.dll
-a----        1/4/2024  3:22 a. m.        1045432 Windows.AI.MachineLearning.dll
-a----        1/4/2024  3:22 a. m.          92672 Windows.AI.MachineLearning.Preview.dll
-a----       28/2/2025  8:24 a. m.         107520 Windows.ApplicationModel.Background.SystemEventsBroker.dll
-a----        1/4/2024  3:22 a. m.          30720 Windows.ApplicationModel.Background.TimeBroker.dll
-a----       28/2/2025  8:24 a. m.        1006592 Windows.ApplicationModel.ConversationalAgent.dll
-a----       28/2/2025  8:24 a. m.          30720 windows.applicationmodel.conversationalagent.internal.proxystub.dll
-a----       28/2/2025  8:24 a. m.          51712 windows.applicationmodel.conversationalagent.proxystub.dll
-a----       28/2/2025  8:23 a. m.         142848 Windows.ApplicationModel.Core.dll
-a----        8/7/2025  4:26 p. m.         600240 windows.applicationmodel.datatransfer.dll
-a----      13/8/2025  10:55 a. m.         714336 Windows.ApplicationModel.dll
-a----      18/5/2025  10:57 a. m.         379392 Windows.ApplicationModel.LockScreen.dll
-a----      13/8/2025  10:55 a. m.        1985936 Windows.ApplicationModel.Store.dll
-a----       28/2/2025  8:24 a. m.          44032 Windows.ApplicationModel.Store.Preview.DOSettings.dll
-a----      18/5/2025  10:58 a. m.         246272 Windows.ApplicationModel.Store.TestingFramework.dll
-a----        8/7/2025  4:26 p. m.         395264 Windows.ApplicationModel.Wallet.dll
-a----      13/8/2025  10:55 a. m.        5634560 Windows.Data.Pdf.dll
-a----      18/5/2025  10:57 a. m.          61440 Windows.Devices.Background.dll
-a----       28/2/2025  8:24 a. m.          11776 Windows.Devices.Background.ps.dll
-a----      13/8/2025  10:55 a. m.        1572352 Windows.Devices.Bluetooth.dll
-a----      18/5/2025  10:57 a. m.          79872 Windows.Devices.Custom.dll
-a----       28/2/2025  8:24 a. m.          12288 Windows.Devices.Custom.ps.dll
-a----      17/6/2025  10:26 a. m.         587904 Windows.Devices.Enumeration.dll
-a----        1/4/2024  3:22 a. m.         118784 Windows.Devices.Haptics.dll
-a----      13/8/2025  10:55 a. m.         205824 Windows.Devices.HumanInterfaceDevice.dll
-a----      13/8/2025  10:55 a. m.         488448 Windows.Devices.Lights.dll
-a----      17/6/2025  10:26 a. m.         318464 Windows.Devices.LowLevel.dll
-a----      17/6/2025  10:26 a. m.         316416 Windows.Devices.Midi.dll
-a----      13/8/2025  10:55 a. m.        2132992 Windows.Devices.Perception.dll
-a----      18/5/2025  10:57 a. m.         337408 Windows.Devices.Picker.dll
-a----      17/6/2025  10:26 a. m.        1197056 Windows.Devices.PointOfService.dll
-a----      17/6/2025  10:26 a. m.          53760 Windows.Devices.Portable.dll
-a----       14/3/2025  7:57 p. m.          65536 Windows.Devices.Printers.dll
-a----        1/4/2024  3:22 a. m.          36864 Windows.Devices.Printers.Extensions.dll
-a----       28/2/2025  8:24 a. m.         164352 Windows.Devices.Radios.dll
-a----        1/4/2024  3:22 a. m.         153600 Windows.Devices.Scanners.dll
-a----      13/8/2025  10:55 a. m.        1176120 Windows.Devices.Sensors.dll
-a----      17/6/2025  10:26 a. m.         110080 Windows.Devices.SerialCommunication.dll
-a----      13/8/2025  10:55 a. m.         505856 Windows.Devices.SmartCards.dll
-a----       14/3/2025  7:57 p. m.         389120 Windows.Devices.SmartCards.Phone.dll
-a----      13/8/2025  10:55 a. m.         220672 Windows.Devices.Usb.dll
-a----      18/5/2025  10:57 a. m.         272384 Windows.Devices.WiFi.dll
-a----      17/6/2025  10:26 a. m.         352256 Windows.Devices.WiFiDirect.dll
-a----        8/7/2025  4:26 p. m.         248832 Windows.Energy.dll
-a----      13/8/2025  10:55 a. m.         599040 Windows.FileExplorer.Common.dll
-a----      13/8/2025  10:55 a. m.         642560 Windows.Gaming.Input.dll
-a----      18/5/2025  10:58 a. m.         278528 Windows.Gaming.Preview.dll
-a----        1/4/2024  3:22 a. m.          69632 Windows.Gaming.UI.GameBar.dll
-a----      17/6/2025  10:27 a. m.         274944 Windows.Gaming.XboxLive.Storage.dll
-a----      13/8/2025  10:55 a. m.        1312768 Windows.Globalization.dll
-a----        1/4/2024  3:22 a. m.          50688 Windows.Globalization.Fontgroups.dll
-a----       28/2/2025  8:24 a. m.         678912 Windows.Globalization.PhoneNumberFormatting.dll
-a----      13/8/2025  10:55 a. m.         167872 Windows.Graphics.Display.BrightnessOverride.dll
-a----        8/7/2025  4:26 p. m.         361632 Windows.Graphics.Display.DisplayEnhancementOverride.dll
-a----       28/2/2025  8:24 a. m.         511968 Windows.Graphics.dll
-a----      18/5/2025  10:58 a. m.        1228288 Windows.Graphics.Printing.3D.dll
-a----      13/8/2025  10:55 a. m.         646656 Windows.Graphics.Printing.dll
-a----        8/7/2025  4:26 p. m.          79872 Windows.Graphics.Printing.ProtectedPrint.dll
-a----      13/8/2025  10:55 a. m.        1315840 Windows.Graphics.Printing.Workflow.dll
-a----      13/8/2025  10:55 a. m.          12800 Windows.Graphics.Printing.Workflow.Native.dll
-a----      13/8/2025  10:55 a. m.         467456 Windows.Internal.Devices.Bluetooth.dll
-a----        8/7/2025  4:26 p. m.         258048 Windows.Internal.Devices.Sensors.dll
-a----      13/8/2025  10:55 a. m.         359424 Windows.Internal.Graphics.Display.DisplayColorManagement.dll
-a----        1/4/2024  3:22 a. m.         159232 Windows.Internal.Graphics.Display.DisplayEnhancementManagement.dll
-a----      13/8/2025  10:55 a. m.         959488 Windows.Internal.Management.dll
-a----        1/4/2024  3:22 a. m.          43008 Windows.Internal.SecurityMitigationsBroker.dll
-a----      18/5/2025  10:57 a. m.          67584 windows.internal.shellcommon.AccountsControlExperience.dll
-a----        1/4/2024  3:22 a. m.          57344 windows.internal.shellcommon.AppResolverModal.dll
-a----        1/4/2024  3:22 a. m.          37888 Windows.Internal.ShellCommon.PrintExperience.dll
-a----       28/2/2025  8:23 a. m.          54784 windows.internal.shellcommon.TokenBrokerModal.dll
-a----      13/8/2025  10:55 a. m.         413184 Windows.Internal.UI.Dialogs.dll
-a----      13/8/2025  10:55 a. m.          82432 Windows.Internal.UI.Logon.ProxyStub.dll
-a----      17/6/2025  10:27 a. m.         338944 Windows.Internal.UI.Shell.WindowTabManager.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.Management.EnrollmentStatusTracking.ConfigProvider.dll
-a----      18/5/2025  10:58 a. m.         280064 Windows.Management.InprocObjects.dll
-a----      18/5/2025  10:58 a. m.         106496 Windows.Management.ModernDeployment.ConfigProviders.dll
-a----      18/5/2025  10:58 a. m.        1172992 Windows.Management.Service.dll
-a----      18/5/2025  10:58 a. m.         144304 Windows.Management.Workplace.dll
-a----        1/4/2024  3:22 a. m.          28672 Windows.Management.Workplace.WorkplaceSettings.dll
-a----        8/7/2025  4:26 p. m.         953856 Windows.Media.Audio.dll
-a----      13/8/2025  10:55 a. m.         755712 Windows.Media.BackgroundMediaPlayback.dll
-a----        1/4/2024  3:22 a. m.          15360 Windows.Media.BackgroundPlayback.exe
-a----      13/8/2025  10:55 a. m.         598160 Windows.Media.Devices.dll
-a----      13/8/2025  10:55 a. m.        5270464 Windows.Media.dll
-a----      17/6/2025  10:26 a. m.        1024000 Windows.Media.Editing.dll
-a----        8/7/2025  4:27 p. m.        1235456 Windows.Media.FaceAnalysis.dll
-a----        8/7/2025  4:26 p. m.         506880 Windows.Media.Import.dll
-a----      13/8/2025  10:55 a. m.         485560 Windows.Media.MediaControl.dll
-a----       28/2/2025  8:24 a. m.         701440 Windows.Media.Ocr.dll
-a----      13/8/2025  10:55 a. m.         753664 Windows.Media.Playback.BackgroundMediaPlayer.dll
-a----      13/8/2025  10:55 a. m.         736768 Windows.Media.Playback.MediaPlayer.dll
-a----        1/4/2024  3:22 a. m.          37376 Windows.Media.Playback.ProxyStub.dll
-a----      13/8/2025  10:55 a. m.        8044640 Windows.Media.Protection.PlayReady.dll
-a----      13/8/2025  10:55 a. m.        1332624 Windows.Media.Speech.dll
-a----        8/7/2025  4:26 p. m.         875520 Windows.Media.Streaming.dll
-a----       1/4/2024  12:30 p. m.          79360 Windows.Media.Streaming.ps.dll
-a----      18/5/2025  10:58 a. m.          84480 Windows.Networking.BackgroundTransfer.BackgroundManagerPolicy.dll
-a----      18/5/2025  10:58 a. m.         887296 Windows.Networking.BackgroundTransfer.dll
-a----      13/8/2025  10:55 a. m.         593920 Windows.Networking.Connectivity.dll
-a----      18/5/2025  10:58 a. m.         690176 Windows.Networking.dll
-a----      13/8/2025  10:55 a. m.         142336 Windows.Networking.HostName.dll
-a----       28/2/2025  8:24 a. m.         292352 Windows.Networking.NetworkOperators.ESim.dll
-a----       28/2/2025  8:23 a. m.         115200 Windows.Networking.NetworkOperators.HotspotAuthentication.dll
-a----        1/4/2024  3:22 a. m.         328192 Windows.Networking.Proximity.dll
-a----        1/4/2024  3:22 a. m.          82432 Windows.Networking.ServiceDiscovery.Dnssd.dll
-a----        8/7/2025  4:26 p. m.         109568 Windows.Networking.Sockets.PushEnabledApplication.dll
-a----      13/8/2025  10:55 a. m.         880640 Windows.Networking.Vpn.dll
-a----        1/4/2024  3:22 a. m.          27648 Windows.Networking.XboxLive.ProxyStub.dll
-a----      18/5/2025  10:58 a. m.         376320 Windows.Payments.dll
-a----       28/2/2025  8:24 a. m.         490208 Windows.Perception.Stub.dll
-a----      18/5/2025  10:58 a. m.         181248 Windows.Security.Authentication.Identity.Provider.dll
-a----        8/7/2025  4:26 p. m.         699904 Windows.Security.Authentication.OnlineId.dll
-a----        8/7/2025  4:26 p. m.         970752 Windows.Security.Authentication.Web.Core.dll
-a----       28/2/2025  8:23 a. m.          88896 Windows.Security.Credentials.UI.CredentialPicker.dll
-a----       28/2/2025  8:23 a. m.         111616 Windows.Security.Credentials.UI.UserConsentVerifier.dll
-a----        1/4/2024  3:22 a. m.          84896 Windows.Security.Integrity.dll
-a----      13/8/2025  10:55 a. m.         812928 Windows.Services.TargetedContent.dll
-a----       28/2/2025  8:24 a. m.          96608 Windows.Shell.ServiceHostBuilder.dll
-a----      13/8/2025  10:55 a. m.        4730144 Windows.StateRepository.dll
-a----      13/8/2025  10:55 a. m.         116128 Windows.StateRepositoryBroker.dll
-a----      13/8/2025  10:55 a. m.         250600 Windows.StateRepositoryClient.dll
-a----      13/8/2025  10:55 a. m.          75992 Windows.StateRepositoryCore.dll
-a----      13/8/2025  10:55 a. m.         316632 Windows.StateRepositoryPS.dll
-a----      13/8/2025  10:55 a. m.         339456 Windows.StateRepositoryUpgrade.dll
-a----      13/8/2025  10:55 a. m.         298624 Windows.Storage.ApplicationData.dll
-a----        1/4/2024  3:22 a. m.         144384 Windows.Storage.Compression.dll
-a----      13/8/2025  10:55 a. m.        7225392 windows.storage.dll
-a----        8/7/2025  4:26 p. m.         184448 Windows.Storage.OneCore.dll
-a----      13/8/2025  10:55 a. m.        1040384 Windows.Storage.Search.dll
-a----      17/6/2025  10:27 a. m.         287232 Windows.System.Diagnostics.dll
-a----        1/4/2024  3:22 a. m.          46592 Windows.System.Diagnostics.Telemetry.PlatformTelemetryClient.dll
-a----        1/4/2024  3:22 a. m.          60416 Windows.System.Diagnostics.TraceReporting.PlatformDiagnosticActions.d
                                                  ll
-a----      13/8/2025  10:55 a. m.        1232904 Windows.System.Launcher.dll
-a----      17/6/2025  10:26 a. m.         175696 Windows.System.Profile.HardwareId.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.System.Profile.PlatformDiagnosticsAndUsageDataSettings.dll
-a----       28/2/2025  8:24 a. m.         134656 Windows.System.Profile.RetailInfo.dll
-a----        1/4/2024  3:22 a. m.          48640 Windows.System.Profile.SystemId.dll
-a----      18/5/2025  10:58 a. m.          44544 Windows.System.Profile.SystemManufacturers.dll
-a----        1/4/2024  3:22 a. m.          17920 Windows.System.RemoteDesktop.dll
-a----      17/6/2025  10:27 a. m.         225792 Windows.System.SystemManagement.dll
-a----        1/4/2024  3:22 a. m.          73728 Windows.System.UserDeviceAssociation.dll
-a----      18/5/2025  10:58 a. m.          70656 Windows.System.UserProfile.DiagnosticsSettings.dll
-a----      13/8/2025  10:54 a. m.         291328 Windows.UI.Accessibility.dll
-a----      13/8/2025  10:55 a. m.        1121280 Windows.UI.Core.TextInput.dll
-a----      13/8/2025  10:55 a. m.        5171200 Windows.UI.Cred.dll
-a----      13/8/2025  10:55 a. m.         334336 Windows.UI.CredDialogController.dll
-a----      13/8/2025  10:55 a. m.        1110488 Windows.UI.dll
-a----      13/8/2025  10:55 a. m.        1232384 Windows.UI.FileExplorer.dll
-a----      13/8/2025  10:55 a. m.        1120256 Windows.UI.Immersive.dll
-a----        1/4/2024  3:22 a. m.        3642368 Windows.UI.Input.Inking.Analysis.dll
-a----      13/8/2025  10:55 a. m.        1435136 Windows.UI.Input.Inking.dll
-a----      18/5/2025  10:58 a. m.         749056 Windows.UI.Search.dll
-a----      17/6/2025  10:27 a. m.        3509760 Windows.UI.Xaml.Controls.dll
-a----      13/8/2025  10:55 a. m.       14861824 Windows.UI.Xaml.dll
-a----       14/3/2025  7:58 p. m.         775680 Windows.UI.Xaml.InkControls.dll
-a----        8/7/2025  4:26 p. m.        1232896 Windows.UI.Xaml.Maps.dll
-a----        8/7/2025  4:26 p. m.         965120 Windows.UI.Xaml.Phone.dll
-a----      13/8/2025  10:55 a. m.         210944 Windows.UI.XamlHost.dll
-a----       28/2/2025  8:24 a. m.          56320 Windows.WARP.JITService.exe
-a----       28/2/2025  8:24 a. m.         161792 Windows.Web.Diagnostics.dll
-a----       28/2/2025  8:23 a. m.         475648 Windows.Web.dll
-a----        8/7/2025  4:26 p. m.         952832 Windows.Web.Http.dll
-a----      13/8/2025  10:55 a. m.        2020616 WindowsCodecs.dll
-a----      13/8/2025  10:55 a. m.         276992 WindowsCodecsExt.dll
-a----      18/5/2025  10:57 a. m.         118784 WindowsDefaultHeatProcessor.dll
-a----      13/8/2025  10:55 a. m.         158080 windowsdefenderapplicationguardcsp.dll
-a----      18/5/2025  10:58 a. m.         227840 windowslivelogin.dll
-a----      18/5/2025  10:58 a. m.          64640 WindowsManagementServiceWinRt.ProxyStub.dll
-a----      18/5/2025  10:57 a. m.         982528 windowsperformancerecordercontrol.dll
-a----      13/8/2025  10:55 a. m.        5027840 windowsudk.shellcommon.dll
-a----      18/5/2025  10:57 a. m.          55296 WinFax.dll
-a----      13/8/2025  10:55 a. m.         895640 winhttp.dll
-a----       28/2/2025  8:24 a. m.          86016 winhttpcom.dll
-a----      13/8/2025  10:55 a. m.        2245320 wininet.dll
-a----       28/2/2025  8:24 a. m.          77072 wininetlui.dll
-a----       14/3/2025  7:58 p. m.          37832 wininitext.dll
-a----       28/2/2025  8:24 a. m.         382464 winipcfile.dll
-a----       28/2/2025  8:24 a. m.         822784 winipcsecproc.dll
-a----        1/4/2024  3:22 a. m.          70656 winipsec.dll
-a----        8/7/2025  4:26 p. m.         157184 Winlangdb.dll
-a----        1/4/2024  3:22 a. m.          35328 winml.dll
-a----      17/6/2025  10:26 a. m.         195864 winmm.dll
-a----      13/8/2025  10:55 a. m.         119384 winmmbase.dll
-a----      17/6/2025  10:26 a. m.        1743360 winmsipc.dll
-a----        1/4/2024  3:22 a. m.          74240 WinMsoIrmProtector.dll
-a----        8/7/2025  4:26 p. m.          20992 winnlsres.dll
-a----      13/8/2025  10:55 a. m.          35208 winnsi.dll
-a----        1/4/2024  3:22 a. m.          70144 WinOpcIrmProtector.dll
-a----        1/4/2024  3:22 a. m.             33 winrm.cmd
-a----        1/4/2024  3:22 a. m.         204072 winrm.vbs
-a----       28/2/2025  8:23 a. m.          46112 winrnr.dll
-a----        1/4/2024  3:22 a. m.          44544 winrs.exe
-a----        1/4/2024  3:22 a. m.         101888 winrscmd.dll
-a----        1/4/2024  3:22 a. m.          25088 winrshost.exe
-a----        1/4/2024  3:22 a. m.           2048 winrsmgr.dll
-a----        1/4/2024  3:22 a. m.           9728 winrssrv.dll
-a----        1/4/2024  3:22 a. m.          17408 WinRTNetMUAHostServer.exe
-a----        1/4/2024  3:22 a. m.         128512 WinRtTracing.dll
-a----      18/5/2025  10:58 a. m.         322560 WinSATAPI.dll
-a----       28/2/2025  8:24 a. m.         210432 WinSCard.dll
-a----        1/4/2024  3:22 a. m.          16384 winshfhc.dll
-a----      13/8/2025  10:55 a. m.         319488 winsku.dll
-a----      13/8/2025  10:55 a. m.         566784 winspool.drv
-a----      18/5/2025  10:58 a. m.         838912 winsqlite3.dll
-a----        1/4/2024  3:22 a. m.          18432 WINSRPC.DLL
-a----      13/8/2025  10:55 a. m.         322856 winsta.dll
-a----        1/4/2024  3:22 a. m.         697344 WinSync.dll
-a----        1/4/2024  3:22 a. m.         191488 WinSyncMetastore.dll
-a----        1/4/2024  3:22 a. m.         114176 WinSyncProviders.dll
-a----      13/8/2025  10:55 a. m.         424624 wintrust.dll
-a----      13/8/2025  10:55 a. m.        1055240 WinTypes.dll
-a----      17/6/2025  10:27 a. m.          87040 WinUICohabitation.dll
-a----        1/4/2024  3:22 a. m.          25600 winusb.dll
-a----        1/4/2024  3:22 a. m.          10240 winver.exe
-a----      13/8/2025  10:55 a. m.         232960 wisp.dll
-a----       28/2/2025  8:24 a. m.          69312 wkscli.dll
-a----        1/4/2024  3:22 a. m.         110080 wkspbrokerAx.dll
-a----        1/4/2024  3:22 a. m.          18432 wksprtPS.dll
-a----      13/8/2025  10:55 a. m.         454040 wlanapi.dll
-a----      13/8/2025  10:55 a. m.         338432 wlancfg.dll
-a----        1/4/2024  3:22 a. m.         191488 wlandlg.dll
-a----      17/6/2025  10:27 a. m.          99328 wlanext.exe
-a----      13/8/2025  10:55 a. m.         332288 wlangpui.dll
-a----       28/2/2025  8:24 a. m.          17920 wlanhlp.dll
-a----        1/4/2024  3:22 a. m.         726528 wlanpref.dll
-a----      17/6/2025  10:27 a. m.         370176 wlanui.dll
-a----        1/4/2024  3:22 a. m.           3072 wlanutil.dll
-a----      13/8/2025  10:55 a. m.         401920 Wldap32.dll
-a----      13/8/2025  10:55 a. m.         370848 wldp.dll
-a----      13/8/2025  10:55 a. m.         133120 wlgpclnt.dll
-a----      18/5/2025  10:58 a. m.         563712 wlidcli.dll
-a----      18/5/2025  10:58 a. m.         242688 wlidcredprov.dll
-a----        1/4/2024  3:22 a. m.         100864 wlidfdp.dll
-a----       28/2/2025  8:23 a. m.          73728 wlidnsp.dll
-a----      17/6/2025  10:27 a. m.         539136 wlidprov.dll
-a----        1/4/2024  3:22 a. m.          30208 wlidres.dll
-a----        8/7/2025  4:26 p. m.         668432 WMADMOD.DLL
-a----        8/7/2025  4:26 p. m.         706576 WMADMOE.DLL
-a----       1/4/2024  12:30 p. m.         263464 WMASF.DLL
-a----      18/5/2025  10:58 a. m.          12288 wmcodecdspps.dll
-a----       1/4/2024  12:30 p. m.          35328 wmdmlog.dll
-a----       1/4/2024  12:30 p. m.          39936 wmdmps.dll
-a----        1/4/2024  3:22 a. m.           5632 wmdrmsdk.dll
-a----      17/6/2025  10:26 a. m.           2560 wmerror.dll
-a----        1/4/2024  3:22 a. m.           5120 wmi.dll
-a----        1/4/2024  3:22 a. m.          41472 wmiclnt.dll
-a----        1/4/2024  3:22 a. m.         138240 wmidcom.dll
-a----      18/5/2025  10:58 a. m.         157696 wmidx.dll
-a----        1/4/2024  3:22 a. m.          24576 wmiprop.dll
-a----        1/4/2024  3:22 a. m.         160768 wmitomi.dll
-a----       28/2/2025  8:24 a. m.        1138688 WMNetMgr.dll
-a----      13/8/2025  10:55 a. m.        9494528 wmp.dll
-a----       28/2/2025  8:24 a. m.         181248 wmpdxm.dll
-a----       28/2/2025  8:24 a. m.         238168 wmpeffects.dll
-a----      17/6/2025  10:26 a. m.         371200 WMPhoto.dll
-a----       28/2/2025  8:24 a. m.           2560 wmploc.DLL
-a----      18/5/2025  10:58 a. m.         120928 wmpps.dll
-a----       31/3/2024  4:23 p. m.         109568 wmpshell.dll
-a----       28/2/2025  8:24 a. m.          16384 wmsgapi.dll
-a----      17/6/2025  10:27 a. m.         866816 WMSPDMOD.DLL
-a----        8/7/2025  4:26 p. m.        1114112 WMSPDMOE.DLL
-a----      17/6/2025  10:26 a. m.        1901816 WMVCORE.DLL
-a----      13/8/2025  10:55 a. m.        2307800 WMVDECOD.DLL
-a----       1/4/2024  12:30 p. m.         188416 wmvdspa.dll
-a----        8/7/2025  4:26 p. m.        2136272 WMVENCOD.DLL
-a----        8/7/2025  4:26 p. m.         291928 WMVSDECD.DLL
-a----        8/7/2025  4:26 p. m.         401920 WMVSENCD.DLL
-a----        8/7/2025  4:26 p. m.         705024 WMVXENCD.DLL
-a----        1/4/2024  3:22 a. m.          29696 WofUtil.dll
-a----        8/7/2025  4:26 p. m.          59904 WordBreakers.dll
-a----      17/6/2025  10:26 a. m.          61952 WorkFoldersRes.dll
-a----      17/6/2025  10:27 a. m.           6144 wow32.dll
-a----       28/2/2025  8:24 a. m.          18432 wowreg32.exe
-a----      13/8/2025  10:55 a. m.        1255936 Wpc.dll
-a----      18/5/2025  10:58 a. m.         653824 WpcWebFilter.dll
-a----      13/8/2025  10:55 a. m.         580608 wpdshext.dll
-a----       28/2/2025  8:24 a. m.          29696 WPDShextAutoplay.exe
-a----       28/2/2025  8:24 a. m.          58880 WPDShServiceObj.dll
-a----       28/2/2025  8:24 a. m.         339968 WPDSp.dll
-a----      13/8/2025  10:55 a. m.        1060864 wpnapps.dll
-a----      13/8/2025  10:55 a. m.         339456 wpnclient.dll
-a----        1/4/2024  3:22 a. m.          11776 WpPortingLibrary.dll
-a----        1/4/2024  3:22 a. m.           4096 ws2help.dll
-a----      13/8/2025  10:55 a. m.         392064 ws2_32.dll
-a----       28/2/2025  8:24 a. m.           8192 wscadminui.exe
-a----      18/5/2025  10:58 a. m.         227848 wscapi.dll
-a----       14/3/2025  7:58 p. m.         180736 wscinterop.dll
-a----       28/2/2025  8:24 a. m.          26112 wscisvif.dll
-a----        1/4/2024  3:22 a. m.          12288 WSClient.dll
-a----       28/2/2025  8:24 a. m.          11264 wscproxystub.dll
-a----      13/8/2025  10:55 a. m.         185344 wscript.exe
-a----       28/2/2025  8:24 a. m.          70656 wscui.cpl
-a----      13/8/2025  10:55 a. m.         627712 WSDApi.dll
-a----      13/8/2025  10:55 a. m.          79360 wsdchngr.dll
-a----        1/4/2024  3:22 a. m.          21504 WsdProviderUtil.dll
-a----      13/8/2025  10:55 a. m.         581120 wsecedit.dll
-a----      18/5/2025  10:57 a. m.          81920 wshbth.dll
-a----       28/2/2025  8:24 a. m.          22016 wshcon.dll
-a----        8/7/2025  4:26 p. m.          16896 wshelper.dll
-a----      13/8/2025  10:55 a. m.          67584 wshext.dll
-a----        1/4/2024  3:22 a. m.          18040 wshhyperv.dll
-a----        1/4/2024  3:22 a. m.          11264 wship6.dll
-a----      13/8/2025  10:55 a. m.         110592 wshom.ocx
-a----        1/4/2024  3:22 a. m.          16384 wshqos.dll
-a----       28/2/2025  8:24 a. m.          15360 wshrm.dll
-a----        1/4/2024  3:22 a. m.          10752 WSHTCPIP.DLL
-a----        1/4/2024  3:22 a. m.          19712 wshunix.dll
-a----      17/6/2025  10:27 a. m.          27136 WsmAgent.dll
-a----        1/4/2024  3:22 a. m.           4675 wsmanconfig_schema.xml
-a----      17/6/2025  10:27 a. m.          37376 WSManHTTPConfig.exe
-a----      17/6/2025  10:27 a. m.          70656 WSManMigrationPlugin.dll
-a----       28/2/2025  8:24 a. m.         147968 WsmAuto.dll
-a----      17/6/2025  10:27 a. m.          10240 wsmplpxy.dll
-a----       28/2/2025  8:24 a. m.          38912 wsmprovhost.exe
-a----        1/4/2024  3:22 a. m.           1559 WsmPty.xsl
-a----      17/6/2025  10:27 a. m.          61952 WsmRes.dll
-a----      17/6/2025  10:27 a. m.        2342400 WsmSvc.dll
-a----        1/4/2024  3:22 a. m.           2426 WsmTxt.xsl
-a----       28/2/2025  8:24 a. m.         242176 WsmWmiPl.dll
-a----        1/4/2024  3:22 a. m.          53760 wsnmp32.dll
-a----        1/4/2024  3:22 a. m.          16384 wsock32.dll
-a----      13/8/2025  10:55 a. m.        1484672 wsp_fs.dll
-a----      13/8/2025  10:55 a. m.        1278848 wsp_health.dll
-a----       28/2/2025  8:24 a. m.         724424 wsp_sr.dll
-a----        1/4/2024  3:22 a. m.          83872 WSTPager.ax
-a----        8/7/2025  4:26 p. m.          51104 wtdccm.dll
-a----        1/4/2024  3:22 a. m.          26544 wtdsensor.dll
-a----      13/8/2025  10:55 a. m.          57912 wtsapi32.dll
-a----      13/8/2025  10:55 a. m.         205200 wuapi.dll
-a----        8/7/2025  4:26 p. m.         275968 wuceffects.dll
-a----        1/4/2024  3:22 a. m.          59904 wudriver.dll
-a----      18/5/2025  10:58 a. m.         119712 wups.dll
-a----      13/8/2025  10:55 a. m.         223744 wusa.exe
-a----      13/8/2025  10:55 a. m.         263592 wusys.dll
-a----       28/2/2025  8:24 a. m.         471552 wvc.dll
-a----      13/8/2025  10:55 a. m.         423936 WwaApi.dll
-a----        1/4/2024  3:22 a. m.          35328 WwaExt.dll
-a----      18/5/2025  10:58 a. m.         910768 WWAHost.exe
-a----       28/2/2025  8:24 a. m.         417368 WWanAPI.dll
-a----      13/8/2025  10:55 a. m.         169984 wwancfg.dll
-a----        1/4/2024  3:22 a. m.           3865 WwanFeatureTests.xml
-a----        1/4/2024  3:22 a. m.          62976 WwanPrfl.dll
-a----        1/4/2024  3:22 a. m.         163688 wwapi.dll
-a----        3/2/2006  8:41 a. m.          14032 x3daudio1_0.dll
-a----       5/3/2007  12:42 p. m.          15128 x3daudio1_1.dll
-a----      22/10/2007  3:37 a. m.          17928 X3DAudio1_2.dll
-a----        5/3/2008  4:00 p. m.          25608 X3DAudio1_3.dll
-a----       30/5/2008  2:17 p. m.          25608 X3DAudio1_4.dll
-a----     27/10/2008  10:04 a. m.          23376 X3DAudio1_5.dll
-a----       16/3/2009  2:18 p. m.          22360 X3DAudio1_6.dll
-a----       4/2/2010  10:01 a. m.          22360 X3DAudio1_7.dll
-a----        3/2/2006  8:42 a. m.         230096 xactengine2_0.dll
-a----      31/3/2006  12:39 p. m.         229584 xactengine2_1.dll
-a----      22/10/2007  3:39 a. m.         267272 xactengine2_10.dll
-a----       31/5/2006  7:24 a. m.         230168 xactengine2_2.dll
-a----       28/7/2006  9:30 a. m.         236824 xactengine2_3.dll
-a----       28/9/2006  4:05 p. m.         237848 xactengine2_4.dll
-a----      8/12/2006  12:02 p. m.         251672 xactengine2_5.dll
-a----       24/1/2007  3:27 p. m.         255848 xactengine2_6.dll
-a----        4/4/2007  6:55 p. m.         261480 xactengine2_7.dll
-a----       20/6/2007  8:46 p. m.         266088 xactengine2_8.dll
-a----      20/7/2007  12:57 a. m.         267112 xactengine2_9.dll
-a----        5/3/2008  4:03 p. m.         238088 xactengine3_0.dll
-a----       30/5/2008  2:18 p. m.         238088 xactengine3_1.dll
-a----      31/7/2008  10:41 a. m.         238088 xactengine3_2.dll
-a----     27/10/2008  10:04 a. m.         235856 xactengine3_3.dll
-a----       16/3/2009  2:18 p. m.         235352 xactengine3_4.dll
-a----        4/9/2009  5:44 p. m.         238936 xactengine3_5.dll
-a----       4/2/2010  10:01 a. m.         238936 xactengine3_6.dll
-a----        2/6/2010  4:55 a. m.         239960 xactengine3_7.dll
-a----       30/5/2008  2:17 p. m.          65032 XAPOFX1_0.dll
-a----      31/7/2008  10:41 a. m.          68616 XAPOFX1_1.dll
-a----     27/10/2008  10:04 a. m.          70992 XAPOFX1_2.dll
-a----        4/9/2009  5:44 p. m.          69464 XAPOFX1_3.dll
-a----       4/2/2010  10:01 a. m.          74072 XAPOFX1_4.dll
-a----        2/6/2010  4:55 a. m.          74072 XAPOFX1_5.dll
-a----        5/3/2008  4:03 p. m.         479752 XAudio2_0.dll
-a----       30/5/2008  2:19 p. m.         507400 XAudio2_1.dll
-a----      31/7/2008  10:40 a. m.         509448 XAudio2_2.dll
-a----     27/10/2008  10:04 a. m.         514384 XAudio2_3.dll
-a----       16/3/2009  2:18 p. m.         517448 XAudio2_4.dll
-a----        4/9/2009  5:44 p. m.         515416 XAudio2_5.dll
-a----       4/2/2010  10:01 a. m.         528216 XAudio2_6.dll
-a----        2/6/2010  4:55 a. m.         527192 XAudio2_7.dll
-a----        1/4/2024  3:22 a. m.           3584 XAudio2_8.dll
-a----        8/7/2025  4:26 p. m.         634880 XAudio2_9.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthManagerProxy.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthTokenBrokerExt.dll
-a----      17/6/2025  10:27 a. m.          23552 XblGameSaveProxy.dll
-a----        1/4/2024  3:22 a. m.          73216 xboxgipsynthetic.dll
-a----        1/4/2024  3:22 a. m.          44544 xcopy.exe
-a----      31/3/2006  12:39 p. m.          62672 xinput1_1.dll
-a----       28/7/2006  9:30 a. m.          62744 xinput1_2.dll
-a----        4/4/2007  6:53 p. m.          81768 xinput1_3.dll
-a----        1/4/2024  3:22 a. m.          37888 XInput1_4.dll
-a----        1/4/2024  3:22 a. m.           9216 XInput9_1_0.dll
-a----      13/8/2025  10:55 a. m.          84992 XInputUap.dll
-a----      13/8/2025  10:55 a. m.         106400 xmlfilter.dll
-a----      13/8/2025  10:55 a. m.         231416 xmllite.dll
-a----        1/4/2024  3:22 a. m.          26112 xmlprovi.dll
-a----      13/8/2025  10:55 a. m.         122880 xolehlp.dll
-a----      18/5/2025  10:58 a. m.         295424 XpsDocumentTargetPrint.dll
-a----       14/3/2025  7:57 p. m.         347648 XpsGdiConverter.dll
-a----      13/8/2025  10:55 a. m.        1031680 XpsPrint.dll
-a----       28/2/2025  8:24 a. m.         257536 xpspushlayer.dll
-a----        1/4/2024  3:22 a. m.        1115648 XpsRasterService.dll
-a----      13/8/2025  10:55 a. m.        1928704 xpsservices.dll
-a----      17/6/2025  10:26 a. m.         165888 XpsToPclmConverter.dll
-a----      17/6/2025  10:26 a. m.          76800 XpsToPwgrConverter.dll
-a----      17/6/2025  10:26 a. m.          66048 XpsToTiffConverter.dll
-a----        1/4/2024  3:22 a. m.           4014 xwizard.dtd
-a----       28/2/2025  8:24 a. m.          64512 xwizard.exe
-a----       28/2/2025  8:24 a. m.         384512 xwizards.dll
-a----       28/2/2025  8:24 a. m.         109056 xwreg.dll
-a----       28/2/2025  8:24 a. m.         214016 xwtpdui.dll
-a----       28/2/2025  8:24 a. m.         126464 xwtpw32.dll
-a----       28/2/2025  8:24 a. m.          84480 zipcontainer.dll
-a----      13/8/2025  10:55 a. m.         484864 zipfldr.dll
-a----       28/2/2025  8:24 a. m.          26624 ztrace_maps.dll


PS C:\WINDOWS\system32> cd ruta/de/tu/carpeta
cd : No se encuentra la ruta de acceso 'C:\WINDOWS\system32\ruta\de\tu\carpeta' porque no existe.
En línea: 1 Carácter: 1
+ cd ruta/de/tu/carpeta
+ ~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (C:\WINDOWS\system32\ruta\de\tu\carpeta:String) [Set-Location], ItemNotF
   oundException
    + FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.SetLocationCommand

PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32>
PS C:\WINDOWS\system32> uhhhjoje8yqid
uhhhjoje8yqid : El término 'uhhhjoje8yqid' no se reconoce como nombre de un cmdlet, función, archivo de script o
programa ejecutable. Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que
dicha ruta es correcta e inténtelo de nuevo.
En línea: 1 Carácter: 1
+ uhhhjoje8yqid
+ ~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (uhhhjoje8yqid:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32> dir


    Directorio: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       1/4/2024  12:27 p. m.                0409
d-----       16/8/2025  8:30 p. m.                1033
d-----       15/3/2025  5:13 p. m.                AdvancedInstallers
d-----       28/2/2025  8:26 a. m.                af-ZA
d-----       28/2/2025  8:26 a. m.                am-ET
d-----        1/4/2024  3:26 a. m.                AppLocker
d-----       28/2/2025  8:26 a. m.                ar-SA
d-----       28/2/2025  8:26 a. m.                as-IN
d-----       28/2/2025  8:26 a. m.                az-Latn-AZ
d-----       28/2/2025  8:26 a. m.                be-BY
d-----       28/2/2025  8:26 a. m.                bg-BG
d-----       28/2/2025  8:26 a. m.                bn-IN
d-----       28/2/2025  8:26 a. m.                bs-Latn-BA
d-----        1/4/2024  3:26 a. m.                Bthprops
d-----       28/2/2025  8:26 a. m.                ca-ES
d-----       28/2/2025  8:26 a. m.                ca-ES-valencia
d-----        1/4/2024  3:34 a. m.                catroot
d-----       28/2/2025  8:26 a. m.                chr-CHER-US
d-----       18/6/2025  6:31 p. m.                Com
d-----        1/4/2024  3:34 a. m.                config
d---s-        1/4/2024  3:34 a. m.                Configuration
d-----       28/2/2025  8:26 a. m.                cs-CZ
d-----       28/2/2025  8:26 a. m.                cy-GB
d-----       28/2/2025  8:26 a. m.                da-DK
d-----        1/4/2024  3:26 a. m.                DDFs
d-----       28/2/2025  8:26 a. m.                de-DE
d---s-       28/2/2025  8:29 a. m.                DiagSvcs
d-----        9/3/2025  6:55 p. m.                directx
d-----      30/8/2025  10:59 a. m.                Dism
d-----        1/4/2024  3:26 a. m.                downlevel
d-----      30/8/2025  10:59 a. m.                Drivers
d-----       1/4/2024  12:27 p. m.                DriverStore
d-----       28/2/2025  8:26 a. m.                el-GR
d-----       28/2/2025  8:19 a. m.                en
d-----       28/2/2025  8:26 a. m.                en-GB
d-----      30/8/2025  10:59 a. m.                en-US
d-----       1/4/2024  12:27 p. m.                es
d-----      30/8/2025  10:59 a. m.                es-ES
d-----      30/8/2025  10:59 a. m.                es-MX
d-----       28/2/2025  8:26 a. m.                et-EE
d-----       28/2/2025  8:26 a. m.                eu-ES
d---s-      30/8/2025  10:59 a. m.                F12
d-----       28/2/2025  8:26 a. m.                fa-IR
d-----       28/2/2025  8:26 a. m.                fi-FI
d-----       28/2/2025  8:26 a. m.                fil-PH
d-----       28/2/2025  8:26 a. m.                fr-CA
d-----       28/2/2025  8:26 a. m.                fr-FR
d-----       28/2/2025  8:19 a. m.                FxsTmp
d-----       28/2/2025  8:26 a. m.                ga-IE
d-----       28/2/2025  8:26 a. m.                gd-GB
d-----       28/2/2025  8:26 a. m.                gl-ES
d-----        1/4/2024  3:26 a. m.                GroupPolicy
d-----        1/4/2024  3:26 a. m.                GroupPolicyUsers
d-----       28/2/2025  8:26 a. m.                gu-IN
d-----       28/2/2025  8:26 a. m.                he-IL
d-----       28/2/2025  8:26 a. m.                hi-IN
d-----       28/2/2025  8:26 a. m.                hr-HR
d-----       28/2/2025  8:26 a. m.                hu-HU
d-----       28/2/2025  8:26 a. m.                hy-AM
d-----        1/4/2024  3:26 a. m.                icsxml
d-----       28/2/2025  8:26 a. m.                id-ID
d-----        1/4/2024  3:26 a. m.                IME
d-----        1/4/2024  3:26 a. m.                inetsrv
d-----        1/4/2024  3:26 a. m.                InputMethod
d-----       11/7/2025  3:31 p. m.                InstallShield
d-----        1/4/2024  3:26 a. m.                Ipmi
d-----       28/2/2025  8:26 a. m.                is-IS
d-----       28/2/2025  8:26 a. m.                it-IT
d-----       28/2/2025  8:26 a. m.                ja-JP
d-----       28/2/2025  8:26 a. m.                ka-GE
d-----        1/4/2024  3:26 a. m.                Keywords
d-----       28/2/2025  8:26 a. m.                kk-KZ
d-----       28/2/2025  8:26 a. m.                km-KH
d-----       28/2/2025  8:26 a. m.                kn-IN
d-----       28/2/2025  8:26 a. m.                ko-KR
d-----       28/2/2025  8:26 a. m.                kok-IN
d-----       28/2/2025  8:26 a. m.                lb-LU
d-----        1/4/2024  3:26 a. m.                Licenses
d-----       28/2/2025  8:26 a. m.                lo-LA
d-----       1/4/2024  12:30 p. m.                LogFiles
d-----       28/2/2025  8:26 a. m.                lt-LT
d-----       28/2/2025  8:26 a. m.                lv-LV
d---s-        1/4/2024  3:26 a. m.                lxss
d-----       1/4/2024  12:29 p. m.                MailContactsCalendarSync
d-----       28/2/2025  8:26 a. m.                mi-NZ
d-----      30/8/2025  10:59 a. m.                migration
d-----       18/6/2025  6:31 p. m.                migwiz
d-----       28/2/2025  8:26 a. m.                mk-MK
d-----       28/2/2025  8:26 a. m.                ml-IN
d-----       28/2/2025  8:26 a. m.                mr-IN
d-----       28/2/2025  8:26 a. m.                ms-MY
d-----        1/4/2024  3:26 a. m.                MSDRM
d-----        1/4/2024  3:26 a. m.                Msdtc
d-----       28/2/2025  8:26 a. m.                mt-MT
d-----       1/4/2024  12:27 p. m.                MUI
d-----       28/2/2025  8:26 a. m.                nb-NO
d-----        1/4/2024  3:26 a. m.                NDF
d-----       28/2/2025  8:26 a. m.                ne-NP
d-----        1/4/2024  3:26 a. m.                NetworkList
d-----       28/2/2025  8:26 a. m.                nl-NL
d-----       28/2/2025  8:26 a. m.                nn-NO
d---s-        1/4/2024  3:26 a. m.                Nui
d-----      30/8/2025  10:59 a. m.                oobe
d-----       28/2/2025  8:26 a. m.                or-IN
d-----       28/2/2025  8:26 a. m.                pa-IN
d-----       28/2/2025  8:26 a. m.                PerceptionSimulation
d-----       28/2/2025  8:26 a. m.                pl-PL
d-----       28/2/2025  8:19 a. m.                Printing_Admin_Scripts
d-----       28/2/2025  8:26 a. m.                pt-BR
d-----       28/2/2025  8:26 a. m.                pt-PT
d-----       28/2/2025  8:26 a. m.                qps-ploc
d-----       28/2/2025  8:26 a. m.                qps-plocm
d-----       28/2/2025  8:26 a. m.                quz-PE
d-----        1/4/2024  3:26 a. m.                ras
d-----        1/4/2024  3:26 a. m.                RasToast
d-----        1/4/2024  3:26 a. m.                Recovery
d-----        1/4/2024  3:26 a. m.                restore
d-----       28/2/2025  8:26 a. m.                ro-RO
d-----       28/2/2025  8:26 a. m.                ru-RU
d-----       11/7/2025  3:31 p. m.                setup
d-----        1/4/2024  3:26 a. m.                ShellExperiences
d-----       28/2/2025  8:26 a. m.                sk-SK
d-----       28/2/2025  8:26 a. m.                sl-SI
d-----       28/2/2025  8:19 a. m.                slmgr
d-----        1/4/2024  3:34 a. m.                SMI
d-----        1/4/2024  3:26 a. m.                Speech
d-----        1/4/2024  3:34 a. m.                Speech_OneCore
d-----        1/4/2024  3:26 a. m.                spp
d-----        1/4/2024  3:26 a. m.                sppui
d-----       28/2/2025  8:26 a. m.                sq-AL
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-BA
d-----       28/2/2025  8:26 a. m.                sr-Cyrl-RS
d-----       28/2/2025  8:26 a. m.                sr-Latn-RS
d-----        1/4/2024  3:26 a. m.                sru
d-----       28/2/2025  8:26 a. m.                sv-SE
d-----       1/4/2024  12:27 p. m.                sysprep
d-----       28/2/2025  8:26 a. m.                ta-IN
d-----        1/4/2024  3:34 a. m.                Tasks
d-----       28/2/2025  8:26 a. m.                te-IN
d-----       28/2/2025  8:26 a. m.                th-TH
d-----       28/2/2025  8:26 a. m.                tr-TR
d-----       28/2/2025  8:26 a. m.                tt-RU
d-----       28/2/2025  8:26 a. m.                ug-CN
d-----       28/2/2025  8:26 a. m.                uk-UA
d-----       28/2/2025  8:26 a. m.                ur-PK
d-----       28/2/2025  8:26 a. m.                uz-Latn-UZ
d-----       28/2/2025  8:26 a. m.                vi-VN
d-----      30/8/2025  10:59 a. m.                wbem
d-----       28/2/2025  8:19 a. m.                WCN
d-----        1/4/2024  3:26 a. m.                WindowsPowerShell
d-----      30/8/2025  10:59 a. m.                WinMetadata
d-----       28/2/2025  8:19 a. m.                winrm
d-----       28/2/2025  8:26 a. m.                zh-CN
d-----       28/2/2025  8:26 a. m.                zh-TW
-a----        1/4/2024  3:22 a. m.           2151 12520437.cpx
-a----        1/4/2024  3:22 a. m.           2233 12520850.cpx
-a----      13/8/2025  10:55 a. m.          13208 3bc29097-7317-41d3-93b9-38a48f99d48a_mssrch.dll
-a----        1/4/2024  3:22 a. m.            232 @AppHelpToast.png
-a----        1/4/2024  3:22 a. m.            308 @AudioToastIcon.png
-a----        1/4/2024  3:22 a. m.            330 @EnrollmentToastIcon.png
-a----        1/4/2024  3:22 a. m.           1070 @VpnToastIcon.png
-a----        1/4/2024  3:22 a. m.            691 @WirelessDisplayToast.png
-a----      18/5/2025  10:58 a. m.         363008 aadauthhelper.dll
-a----      13/8/2025  10:55 a. m.        1259520 aadtb.dll
-a----      18/5/2025  10:57 a. m.         186296 aadWamExtension.dll
-a----      18/5/2025  10:57 a. m.         457216 AarSvc.dll
-a----      18/5/2025  10:57 a. m.         327680 AboveLockAppHost.dll
-a----      18/5/2025  10:57 a. m.         244224 accessibilitycpl.dll
-a----      31/3/2024  12:46 p. m.         213504 accountaccessor.dll
-a----      31/3/2024  12:44 p. m.         310784 AccountsRt.dll
-a----      13/8/2025  10:55 a. m.        2530944 AcGenral.dll
-a----      13/8/2025  10:55 a. m.         462336 AcLayers.dll
-a----        1/4/2024  3:22 a. m.           9216 acledit.dll
-a----      18/5/2025  10:57 a. m.         432640 aclui.dll
-a----      13/8/2025  10:55 a. m.         109568 acppage.dll
-a----      13/8/2025  10:55 a. m.         482816 AcSpecfc.dll
-a----       28/2/2025  8:24 a. m.         278528 ActionCenter.dll
-a----       28/2/2025  8:24 a. m.         108544 ActionCenterCPL.dll
-a----       28/2/2025  8:24 a. m.         136192 ActivationClient.dll
-a----      13/8/2025  10:55 a. m.         750080 ActivationManager.dll
-a----        1/4/2024  3:22 a. m.         228864 activeds.dll
-a----        1/4/2024  3:22 a. m.         112128 activeds.tlb
-a----       28/2/2025  8:24 a. m.        1417216 ActiveSyncProvider.dll
-a----      17/6/2025  10:26 a. m.         187904 actxprxy.dll
-a----        1/4/2024  3:22 a. m.          73728 AcWinRT.dll
-a----      17/6/2025  10:27 a. m.          38912 acwow64.dll
-a----       28/2/2025  8:24 a. m.          90112 AcXtrnal.dll
-a----        1/4/2024  3:22 a. m.          45056 AdaptiveCards.dll
-a----       28/2/2025  8:24 a. m.          54272 AddressParser.dll
-a----       14/3/2025  7:58 p. m.         436736 AdmTmpl.dll
-a----      18/5/2025  10:57 a. m.          71680 adprovider.dll
-a----       14/3/2025  7:57 p. m.         104448 adrclient.dll
-a----        1/4/2024  3:22 a. m.         201728 adsldp.dll
-a----       28/2/2025  8:24 a. m.         211968 adsldpc.dll
-a----        1/4/2024  3:22 a. m.          87040 adsmsext.dll
-a----        1/4/2024  3:22 a. m.         292864 adsnt.dll
-a----        8/7/2025  4:26 p. m.         940544 adtschema.dll
-a----        8/7/2025  4:26 p. m.         513960 advapi32.dll
-a----      17/6/2025  10:27 a. m.           2560 advapi32res.dll
-a----        1/4/2024  3:22 a. m.         124416 advpack.dll
-a----        1/4/2024  3:22 a. m.          30720 aeevts.dll
-a----      13/8/2025  10:55 a. m.         538224 aepic.dll
-a----      18/5/2025  10:57 a. m.         793088 agentactivationruntime.dll
-a----       28/2/2025  8:24 a. m.          13824 agentactivationruntimestarter.exe
-a----      18/5/2025  10:57 a. m.         837120 agentactivationruntimewindows.dll
-a----       31/3/2024  3:24 p. m.          18944 amcompat.tlb
-a----        1/4/2024  3:22 a. m.          72192 amsi.dll
-a----        1/4/2024  3:22 a. m.          82944 amstream.dll
-a----        1/4/2024  3:22 a. m.         212992 apds.dll
-a----      31/3/2024  12:47 p. m.          51712 APHostClient.dll
-a----      13/8/2025  10:55 a. m.         138240 ApiSetHost.AppExecutionAlias.dll
-a----      13/8/2025  10:55 a. m.         765552 AppContracts.dll
-a----       28/2/2025  8:23 a. m.         186368 AppExtension.dll
-a----      13/8/2025  10:55 a. m.         705072 apphelp.dll
-a----      18/5/2025  10:57 a. m.          30208 Apphlpdm.dll
-a----       28/2/2025  8:24 a. m.          57448 appidapi.dll
-a----       1/4/2024  12:30 p. m.         323584 AppIdPolicyEngineApi.dll
-a----       28/2/2025  8:24 a. m.          22016 appidtel.exe
-a----        1/4/2024  3:22 a. m.          45056 AppInstallerPrompt.Desktop.dll
-a----      13/8/2025  10:55 a. m.         291840 AppLockerCSP.dll
-a----       1/4/2024  12:30 p. m.         141312 AppManagementConfiguration.dll
-a----       1/4/2024  12:30 p. m.         162816 appmgmts.dll
-a----       1/4/2024  12:30 p. m.         378880 appmgr.dll
-a----      18/5/2025  10:58 a. m.         117760 AppointmentActivation.dll
-a----       28/2/2025  8:24 a. m.         602112 AppointmentApis.dll
-a----        8/7/2025  4:26 p. m.          11264 apprepapi.dll
-a----      13/8/2025  10:55 a. m.         614184 AppResolver.dll
-a----       28/2/2025  8:24 a. m.          27056 AppVClientPS.dll
-a----       28/2/2025  8:24 a. m.         144816 AppVDllSurrogate.exe
-a----        8/7/2025  4:26 p. m.        1282472 AppVEntSubsystems32.dll
-a----       12/3/2025  3:19 a. m.         652647 appverif.chm
-a----       12/3/2025  3:19 a. m.         108632 appverif.exe
-a----       12/3/2025  3:19 a. m.         108608 appverifUI.dll
-a----       28/2/2025  8:24 a. m.          15280 AppVSentinel.dll
-a----       28/2/2025  8:24 a. m.          19776 AppVTerminator.dll
-a----      13/8/2025  10:55 a. m.         534016 appwiz.cpl
-a----      13/8/2025  10:55 a. m.         353152 AppxAllUserStore.dll
-a----      18/5/2025  10:57 a. m.         215496 AppxApplicabilityEngine.dll
-a----      13/8/2025  10:55 a. m.        1145112 AppXDeploymentClient.dll
-a----      13/8/2025  10:55 a. m.        2167680 AppxPackaging.dll
-a----        1/4/2024  3:22 a. m.           3497 AppxProvisioning.xml
-a----      13/8/2025  10:55 a. m.         345600 AppxSip.dll
-a----      13/8/2025  10:54 a. m.        1237504 archiveint.dll
-a----       28/2/2025  8:24 a. m.          23040 ARP.EXE
-a----        1/4/2024  3:22 a. m.           2560 asferror.dll
-a----        1/4/2024  3:22 a. m.          23968 aspnet_counters.dll
-a----        1/4/2024  3:22 a. m.          54272 AssignedAccessRuntime.dll
-a----        1/4/2024  3:22 a. m.          77312 asycfilt.dll
-a----        1/4/2024  3:22 a. m.          25600 at.exe
-a----      18/5/2025  10:57 a. m.         103424 AtBroker.exe
-a----      18/5/2025  10:57 a. m.          84480 atl.dll
-a----        1/4/2024  3:22 a. m.          41984 atlthunk.dll
-a----      13/8/2025  10:55 a. m.          45568 atmlib.dll
-a----        1/4/2024  3:22 a. m.          19968 attrib.exe
-a----       1/4/2024  12:30 p. m.         247808 audiodev.dll
-a----      13/8/2025  10:55 a. m.        1836752 AudioEng.dll
-a----      13/8/2025  10:55 a. m.         414888 AUDIOKSE.dll
-a----      13/8/2025  10:55 a. m.        1541880 AudioSes.dll
-a----      17/6/2025  10:26 a. m.         127488 AuditNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          34304 auditpol.exe
-a----       28/2/2025  8:24 a. m.          64512 auditpolcore.dll
-a----      17/6/2025  10:26 a. m.          61440 AuditPolicyGPInterop.dll
-a----      17/6/2025  10:26 a. m.          95744 auditpolmsg.dll
-a----       28/2/2025  8:23 a. m.         158720 AuthBroker.dll
-a----      18/5/2025  10:58 a. m.         109568 AuthBrokerUI.dll
-a----      18/5/2025  10:57 a. m.          59392 AuthExt.dll
-a----        8/7/2025  4:26 p. m.         341504 authfwcfg.dll
-a----        1/4/2024  3:22 a. m.          28160 AuthFWGP.dll
-a----      13/8/2025  10:55 a. m.        5446656 AuthFWSnapin.dll
-a----        1/4/2024  3:22 a. m.         113152 AuthFWWizFwk.dll
-a----      13/8/2025  10:55 a. m.         223744 authui.dll
-a----      17/6/2025  10:27 a. m.         191488 authz.dll
-a----        1/4/2024  3:22 a. m.         966144 autochk.exe
-a----      13/8/2025  10:55 a. m.          58880 autofstx.exe
-a----        8/7/2025  4:26 p. m.          53248 AutomaticAppSignInPolicy.dll
-a----      18/5/2025  10:58 a. m.         151552 autopilot.dll
-a----       28/2/2025  8:24 a. m.         157696 autoplay.dll
-a----        1/4/2024  3:22 a. m.          73216 avicap32.dll
-a----        1/4/2024  3:22 a. m.         100864 avifil32.dll
-a----      17/6/2025  10:26 a. m.          30048 avrt.dll
-a----        1/4/2024  3:22 a. m.          41587 azman.msc
-a----       28/2/2025  8:24 a. m.         510464 azroles.dll
-a----        1/4/2024  3:22 a. m.         330240 azroleui.dll
-a----        1/4/2024  3:22 a. m.          26112 AzSqlExt.dll
-a----        1/4/2024  3:22 a. m.          62464 BackgroundMediaPolicy.dll
-a----        1/4/2024  3:22 a. m.          20288 backgroundTaskHost.exe
-a----        1/4/2024  3:22 a. m.          35328 BackgroundTransferHost.exe
-a----       28/2/2025  8:23 a. m.          13312 BamSettingsClient.dll
-a----       28/2/2025  8:24 a. m.         203696 basecsp.dll
-a----      13/8/2025  10:55 a. m.          85504 batmeter.dll
-a----        1/4/2024  3:22 a. m.          82944 bcastdvr.proxy.dll
-a----        1/4/2024  3:22 a. m.          89088 BcastDVRBroker.dll
-a----       28/2/2025  8:24 a. m.         381952 BcastDVRClient.dll
-a----       28/2/2025  8:24 a. m.         201728 BcastDVRCommon.dll
-a----      17/6/2025  10:26 a. m.         115760 bcd.dll
-a----      18/5/2025  10:57 a. m.         304840 BCP47Langs.dll
-a----      18/5/2025  10:57 a. m.         162304 BCP47mrm.dll
-a----      13/8/2025  10:55 a. m.         102312 bcrypt.dll
-a----      13/8/2025  10:55 a. m.         427200 bcryptprimitives.dll
-a----       28/2/2025  8:24 a. m.          88888 bdaplgin.ax
-a----      13/8/2025  10:55 a. m.         108032 bidispl.dll
-a----      13/8/2025  10:55 a. m.        6989824 BingMaps.dll
-a----       28/2/2025  8:24 a. m.         600064 BingOnlineServices.dll
-a----      13/8/2025  10:55 a. m.         343552 BioCredProv.dll
-a----      13/8/2025  10:55 a. m.         280064 BitLockerCsp.dll
-a----        1/4/2024  3:22 a. m.         191488 bitsadmin.exe
-a----       28/2/2025  8:24 a. m.          27648 bitsperf.dll
-a----       28/2/2025  8:24 a. m.          51200 BitsProxy.dll
-a----      13/8/2025  10:55 a. m.         320256 biwinrt.dll
-a----      13/8/2025  10:54 a. m.         182272 BluetoothApis.dll
-a----      17/6/2025  10:26 a. m.          84480 BluetoothOppPushClient.dll
-a----        1/4/2024  3:22 a. m.        3170304 boot.sdi
-a----        1/4/2024  3:22 a. m.          22984 bopomofo.uce
-a----        1/4/2024  3:22 a. m.          16384 BrokerFileDialog.dat
-a----        1/4/2024  3:22 a. m.         102400 BrokerFileDialog.dll
-a----        1/4/2024  3:22 a. m.          45056 browcli.dll
-a----        1/4/2024  3:22 a. m.          12288 browseui.dll
-a----      13/8/2025  10:55 a. m.         909824 BTAGService.dll
-a----      18/5/2025  10:57 a. m.         213504 bthprops.cpl
-a----      18/5/2025  10:57 a. m.         114688 BthRadioMedia.dll
-a----      13/8/2025  10:55 a. m.         151040 BthTelemetry.dll
-a----      17/6/2025  10:26 a. m.          38400 bthudtask.exe
-a----       28/2/2025  8:24 a. m.         125440 btpanui.dll
-a----        1/4/2024  3:22 a. m.          57856 BWContextHandler.dll
-a----       28/2/2025  8:23 a. m.          71168 ByteCodeGenerator.exe
-a----        8/7/2025  4:26 p. m.          87040 cabapi.dll
-a----        1/4/2024  3:22 a. m.         123928 cabinet.dll
-a----      13/8/2025  10:55 a. m.         176128 cabview.dll
-a----        1/4/2024  3:22 a. m.          28160 cacls.exe
-a----       28/2/2025  8:24 a. m.          26624 calc.exe
-a----      13/8/2025  10:55 a. m.          77312 CallButtons.dll
-a----      17/6/2025  10:26 a. m.          15360 CallButtons.ProxyStub.dll
-a----        1/4/2024  3:22 a. m.         146944 CallHistoryClient.dll
-a----        1/4/2024  3:22 a. m.          97280 CameraCaptureUI.dll
-a----       1/4/2024  12:30 p. m.          34120 CameraSettingsUIHost.exe
-a----        1/4/2024  3:22 a. m.          23184 camext.dll
-a----      13/8/2025  10:55 a. m.         344064 CapabilityAccessManagerClient.dll
-a----      17/6/2025  10:26 a. m.         306368 capauthz.dll
-a----      18/5/2025  10:57 a. m.          75776 capiprovider.dll
-a----        1/4/2024  3:22 a. m.          20992 capisp.dll
-a----       1/4/2024  12:30 p. m.          91648 CastingShellExt.dll
-a----        1/4/2024  3:22 a. m.         395776 catsrv.dll
-a----        1/4/2024  3:22 a. m.          24064 catsrvps.dll
-a----        1/4/2024  3:22 a. m.         419328 catsrvut.dll
-a----       28/2/2025  8:24 a. m.          72192 cca.dll
-a----        1/4/2024  3:22 a. m.         857088 cdosys.dll
-a----      13/8/2025  10:55 a. m.        5165568 cdp.dll
-a----      13/8/2025  10:55 a. m.        2422784 cdprt.dll
-a----        1/4/2024  3:22 a. m.         212992 cemapi.dll
-a----        1/4/2024  3:22 a. m.          33280 cero.rs
-a----      13/8/2025  10:55 a. m.         714752 certca.dll
-a----      13/8/2025  10:55 a. m.         397312 certcli.dll
-a----        8/7/2025  4:26 p. m.          39424 certCredProvider.dll
-a----       28/2/2025  8:24 a. m.          56320 certenc.dll
-a----      13/8/2025  10:55 a. m.        2461696 CertEnroll.dll
-a----      13/8/2025  10:55 a. m.          84992 CertEnrollCtrl.exe
-a----      13/8/2025  10:55 a. m.         338944 CertEnrollUI.dll
-a----        1/4/2024  3:22 a. m.          63081 certlm.msc
-a----        1/4/2024  3:22 a. m.        2009600 certmgr.dll
-a----        1/4/2024  3:22 a. m.          63070 certmgr.msc
-a----        1/4/2024  3:22 a. m.          57344 CertPKICmdlet.dll
-a----      18/5/2025  10:58 a. m.         146432 CertPolEng.dll
-a----      13/8/2025  10:55 a. m.         406528 certreq.exe
-a----      13/8/2025  10:55 a. m.        1307136 certutil.exe
-a----       1/4/2024  12:30 p. m.         241664 cewmdm.dll
-a----       28/2/2025  8:24 a. m.          67072 cfgbkend.dll
-a----      17/6/2025  10:26 a. m.         268656 cfgmgr32.dll
-a----        1/4/2024  3:22 a. m.          36272 cfmifs.dll
-a----        8/7/2025  4:26 p. m.          10240 cfmifsproxy.dll
-a----      13/8/2025  10:55 a. m.        5850112 Chakra.dll
-a----      18/5/2025  10:58 a. m.         131072 Chakradiag.dll
-a----       14/3/2025  7:58 p. m.         123392 Chakrathunk.dll
-a----      13/8/2025  10:55 a. m.         257536 charmap.exe
-a----        1/4/2024  3:22 a. m.         110592 chartv.dll
-a----       28/2/2025  8:24 a. m.         531968 ChatApis.dll
-a----        1/4/2024  3:22 a. m.          12800 chcp.com
-a----       28/2/2025  8:24 a. m.          36352 CheckNetIsolation.exe
-a----        1/4/2024  3:22 a. m.          23552 chkdsk.exe
-a----        1/4/2024  3:22 a. m.          19968 chkntfs.exe
-a----        1/4/2024  3:22 a. m.          28672 choice.exe
-a----        1/4/2024  3:22 a. m.         167640 chs_singlechar_pinyin.dat
-a----        1/4/2024  3:22 a. m.          11264 CHxReadingStringIME.dll
-a----        8/7/2025  4:26 p. m.         164352 cic.dll
-a----        1/4/2024  3:22 a. m.          42496 cipher.exe
-a----       1/4/2024  12:30 p. m.          33280 CIWmi.dll
-a----        1/4/2024  3:22 a. m.         519504 clbcatq.dll
-a----        8/7/2025  4:26 p. m.         145920 cldapi.dll
-a----        8/7/2025  4:26 p. m.         265728 cleanmgr.exe
-a----      13/8/2025  10:55 a. m.          72704 clfsw32.dll
-a----        1/4/2024  3:22 a. m.          80896 cliconfg.dll
-a----        1/4/2024  3:22 a. m.          29184 cliconfg.exe
-a----        1/4/2024  3:22 a. m.          37376 cliconfg.rll
-a----        1/4/2024  3:22 a. m.          25600 clip.exe
-a----      18/5/2025  10:58 a. m.         169984 ClipboardServer.dll
-a----       28/2/2025  8:24 a. m.         196912 Clipc.dll
-a----      13/8/2025  10:55 a. m.        1236896 CloudExperienceHostCommon.dll
-a----      18/5/2025  10:57 a. m.         212384 CloudExperienceHostUser.dll
-a----      18/5/2025  10:57 a. m.          72368 CloudNotifications.exe
-a----        1/4/2024  3:22 a. m.          14336 clrhost.dll
-a----      13/8/2025  10:55 a. m.        1034752 clusapi.dll
-a----        1/4/2024  3:22 a. m.          33792 cmcfg32.dll
-a----      13/8/2025  10:55 a. m.         286208 cmd.exe
-a----      18/5/2025  10:57 a. m.          34304 cmdext.dll
-a----        1/4/2024  3:22 a. m.         495616 cmdial32.dll
-a----        1/4/2024  3:22 a. m.          17920 cmdkey.exe
-a----        1/4/2024  3:22 a. m.          47616 cmdl32.exe
-a----      17/6/2025  10:26 a. m.          24576 cmgrcspps.dll
-a----        8/7/2025  4:26 p. m.         193936 cmifw.dll
-a----       28/2/2025  8:24 a. m.          31232 cmintegrator.dll
-a----        1/4/2024  3:22 a. m.          33792 cmlua.dll
-a----      13/8/2025  10:55 a. m.          90624 cmmon32.exe
-a----        1/4/2024  3:22 a. m.          24576 cmpbk32.dll
-a----        1/4/2024  3:22 a. m.          89600 cmstp.exe
-a----        1/4/2024  3:22 a. m.          16384 cmstplua.dll
-a----        1/4/2024  3:22 a. m.          46592 cmutil.dll
-a----        1/4/2024  3:22 a. m.         105472 cngcredui.dll
-a----      18/5/2025  10:57 a. m.          78848 cngprovider.dll
-a----        1/4/2024  3:22 a. m.          35840 cnvfat.dll
-a----        1/4/2024  3:22 a. m.          27648 cob-au.rs
-a----        1/4/2024  3:22 a. m.          70144 colbact.dll
-a----        8/7/2025  4:26 p. m.         206144 COLORCNV.DLL
-a----       28/2/2025  8:24 a. m.          86528 colorcpl.exe
-a----      13/8/2025  10:55 a. m.         136192 colorui.dll
-a----      13/8/2025  10:55 a. m.        2675976 combase.dll
-a----        1/4/2024  3:22 a. m.           8704 comcat.dll
-a----        8/7/2025  4:26 p. m.         584576 comctl32.dll
-a----      13/8/2025  10:55 a. m.         738304 comdlg32.dll
-a----        1/4/2024  3:22 a. m.         124118 comexp.msc
-a----      18/5/2025  10:57 a. m.         388040 coml2.dll
-a----        1/4/2024  3:22 a. m.          24064 comp.exe
-a----        1/4/2024  3:22 a. m.          43008 compact.exe
-a----        1/4/2024  3:22 a. m.         113256 compmgmt.msc
-a----        1/4/2024  3:22 a. m.           8960 compobj.dll
-a----      18/5/2025  10:57 a. m.         104960 ComposableShellProxyStub.dll
-a----      13/8/2025  10:55 a. m.         192184 CompPkgSup.dll
-a----       28/2/2025  8:24 a. m.         101376 compstui.dll
-a----        1/4/2024  3:22 a. m.          47616 ComputerDefaults.exe
-a----       28/2/2025  8:24 a. m.         117760 comrepl.dll
-a----      17/6/2025  10:26 a. m.           2560 comres.dll
-a----        1/4/2024  3:22 a. m.         233984 comsnap.dll
-a----       28/2/2025  8:24 a. m.        1364480 comsvcs.dll
-a----        1/4/2024  3:22 a. m.         631808 comuid.dll
-a----       11/6/2025  5:25 a. m.         259688 concrt140.dll
-a----      20/10/2024  3:58 p. m.         570936 concrt140d.dll
-a----      18/5/2025  10:57 a. m.          69632 ConfigureExpandedStorage.dll
-a----        1/4/2024  3:22 a. m.         256512 connect.dll
-a----        1/4/2024  3:22 a. m.          41984 ConnectedAccountState.dll
-a----       28/2/2025  8:24 a. m.         143872 console.dll
-a----      13/8/2025  10:55 a. m.         299520 ConsoleLogon.dll
-a----        8/7/2025  4:26 p. m.          81920 ContactActivation.dll
-a----       28/2/2025  8:24 a. m.         784896 ContactApis.dll
-a----      13/8/2025  10:55 a. m.         246272 container.dll
-a----      13/8/2025  10:55 a. m.        1397632 ContentDeliveryManager.Utilities.dll
-a----      17/6/2025  10:26 a. m.          99840 control.exe
-a----        1/4/2024  6:54 p. m.         275448 ControlLib32.dll
-a----        1/4/2024  3:22 a. m.          18944 convert.exe
-ar---      18/5/2025  10:58 a. m.         175168 coreglobconfig.dll
-a----      18/5/2025  10:57 a. m.         263680 CoreMas.dll
-a----      17/6/2025  10:26 a. m.         894120 CoreMessaging.dll
-a----       1/4/2024  12:30 p. m.          19968 CoreMmRes.dll
-a----       28/2/2025  8:24 a. m.         155064 CorePrivacySettingsStore.dll
-a----      17/6/2025  10:26 a. m.         466944 CoreShellAPI.dll
-a----      13/8/2025  10:55 a. m.        2708088 CoreUIComponents.dll
-a----        8/7/2025  4:26 p. m.          72704 correngine.dll
-a----      13/8/2025  10:55 a. m.         428544 CPFilters.dll
-a----        8/7/2025  4:26 p. m.         163240 CredentialUIBroker.exe
-a----        1/4/2024  3:22 a. m.          88576 CredProv2faHelper.dll
-a----      17/6/2025  10:26 a. m.          51712 CredProvCommonCore.dll
-a----        8/7/2025  4:26 p. m.         525824 CredProvDataModel.dll
-a----      13/8/2025  10:55 a. m.         105472 CredProvHelper.dll
-a----      13/8/2025  10:55 a. m.         349184 credprovhost.dll
-a----      13/8/2025  10:55 a. m.         327680 credprovs.dll
-a----      13/8/2025  10:55 a. m.         161792 credprovslegacy.dll
-a----        8/7/2025  4:26 p. m.          20480 credssp.dll
-a----      18/5/2025  10:57 a. m.          66560 credui.dll
-a----       14/3/2025  7:57 p. m.          31744 credwiz.exe
-a----        1/4/2024  3:22 a. m.         149019 crtdll.dll
-a----      13/8/2025  10:55 a. m.        1066600 crypt32.dll
-a----      13/8/2025  10:55 a. m.          33160 cryptbase.dll
-a----       28/2/2025  8:24 a. m.          26624 cryptdlg.dll
-a----        1/4/2024  3:22 a. m.          59904 cryptdll.dll
-a----        1/4/2024  3:22 a. m.          60416 cryptext.dll
-a----      18/5/2025  10:57 a. m.         170008 cryptnet.dll
-a----      13/8/2025  10:55 a. m.         389632 cryptngc.dll
-a----      18/5/2025  10:57 a. m.        1639400 cryptoss.dll
-a----        1/4/2024  3:22 a. m.         256512 CryptoWinRT.dll
-a----      13/8/2025  10:55 a. m.          77032 cryptsp.dll
-a----        1/4/2024  3:22 a. m.          53248 crypttpmeksvc.dll
-a----      18/5/2025  10:57 a. m.         296960 cryptui.dll
-a----        1/4/2024  3:22 a. m.         107008 cryptuiwizard.dll
-a----       28/2/2025  8:23 a. m.         101712 cryptxml.dll
-a----        1/4/2024  3:22 a. m.          41472 cscapi.dll
-a----        1/4/2024  3:22 a. m.          23040 cscdll.dll
-a----      18/5/2025  10:58 a. m.         197632 cscobj.dll
-a----      13/8/2025  10:55 a. m.         176640 cscript.exe
-a----        1/4/2024  3:22 a. m.          40448 csrr.rs
-a----        8/7/2025  4:26 p. m.          73956 ctac.json
-a----      18/5/2025  10:58 a. m.          38400 ctfmon.exe
-a----        1/4/2024  3:22 a. m.          27136 ctl3d32.dll
-a----        1/4/2024  3:22 a. m.          75264 cttune.exe
-a----        1/4/2024  3:22 a. m.          35840 cttunesvr.exe
-a----      13/8/2025  10:54 a. m.         633432 curl.exe
-a----       12/3/2025  3:19 a. m.          16264 cuzzapi.dll
-a----        1/4/2024  3:22 a. m.         225792 C_G18030.DLL
-a----        1/4/2024  3:22 a. m.          12800 c_GSM7.DLL
-a----        1/4/2024  3:22 a. m.          14848 C_IS2022.DLL
-a----        1/4/2024  3:22 a. m.          12800 C_ISCII.DLL
-a----      13/8/2025  10:55 a. m.        5387104 d2d1.dll
-a----       12/3/2025  3:26 a. m.         332800 D2D1Debug2.dll
-a----        1/4/2024  3:22 a. m.        1063424 d3d10.dll
-a----       28/2/2025  8:24 a. m.          34816 d3d10core.dll
-a----      18/5/2025  10:57 a. m.         339936 d3d10level9.dll
-a----       12/3/2025  3:26 a. m.          19024 d3d10ref.dll
-a----       12/3/2025  3:26 a. m.          18984 d3d10sdklayers.dll
-a----      13/8/2025  10:55 a. m.        7089592 d3d10warp.dll
-a----       28/2/2025  8:24 a. m.         156672 d3d10_1.dll
-a----       28/2/2025  8:24 a. m.          35840 d3d10_1core.dll
-a----      13/8/2025  10:55 a. m.        2058320 d3d11.dll
-a----        8/7/2025  4:26 p. m.         461312 d3d11on12.dll
-a----       12/3/2025  3:26 a. m.         645672 d3d11ref.dll
-a----       12/3/2025  3:26 a. m.         575488 d3d11sdklayers.dll
-a----       12/3/2025  3:26 a. m.         698368 d3d11_1sdklayers.dll
-a----       12/3/2025  3:26 a. m.         936960 d3d11_2sdklayers.dll
-a----      18/5/2025  10:57 a. m.         101288 D3D12.dll
-a----      13/8/2025  10:55 a. m.        2161120 D3D12Core.dll
-a----      13/8/2025  10:55 a. m.         740864 d3d8.dll
-a----        8/7/2025  4:26 p. m.          13312 d3d8thk.dll
-a----      13/8/2025  10:55 a. m.        1567112 d3d9.dll
-a----      13/8/2025  10:55 a. m.         611840 d3d9on12.dll
-a----       12/3/2007  4:42 p. m.        1123696 D3DCompiler_33.dll
-a----       16/5/2007  4:45 p. m.        1124720 D3DCompiler_34.dll
-a----       19/7/2007  6:14 p. m.        1358192 D3DCompiler_35.dll
-a----      12/10/2007  3:14 p. m.        1374232 D3DCompiler_36.dll
-a----        5/3/2008  3:56 p. m.        1420824 D3DCompiler_37.dll
-a----       30/5/2008  2:11 p. m.        1491992 D3DCompiler_38.dll
-a----      10/7/2008  11:00 a. m.        1493528 D3DCompiler_39.dll
-a----      15/10/2008  6:22 a. m.        2036576 D3DCompiler_40.dll
-a----        9/3/2009  3:27 p. m.        1846632 D3DCompiler_41.dll
-a----        4/9/2009  5:29 p. m.        1974616 D3DCompiler_42.dll
-a----      26/5/2010  11:41 a. m.        2106216 D3DCompiler_43.dll
-a----        8/7/2025  4:26 p. m.        4091904 D3DCompiler_47.dll
-a----        4/9/2009  5:29 p. m.        5501792 d3dcsx_42.dll
-a----      26/5/2010  11:41 a. m.        1868128 d3dcsx_43.dll
-a----      17/6/2025  10:26 a. m.         329728 d3dim.dll
-a----      17/6/2025  10:26 a. m.         404992 d3dim700.dll
-a----      17/6/2025  10:26 a. m.         596480 d3dramp.dll
-a----       12/3/2025  3:26 a. m.         376832 d3dref9.dll
-a----      18/5/2025  10:57 a. m.         128704 D3DSCache.dll
-a----      29/11/2006  1:06 p. m.         440080 d3dx10.dll
-a----       15/3/2007  4:57 p. m.         443752 d3dx10_33.dll
-a----       16/5/2007  4:45 p. m.         443752 d3dx10_34.dll
-a----       19/7/2007  6:14 p. m.         444776 d3dx10_35.dll
-a----       2/10/2007  9:56 a. m.         444776 d3dx10_36.dll
-a----       5/2/2008  11:07 p. m.         462864 d3dx10_37.dll
-a----       30/5/2008  2:11 p. m.         467984 d3dx10_38.dll
-a----      10/7/2008  11:01 a. m.         467984 d3dx10_39.dll
-a----      15/10/2008  6:22 a. m.         452440 d3dx10_40.dll
-a----        9/3/2009  3:27 p. m.         453456 d3dx10_41.dll
-a----        4/9/2009  5:29 p. m.         453456 d3dx10_42.dll
-a----      26/5/2010  11:41 a. m.         470880 d3dx10_43.dll
-a----        4/9/2009  5:29 p. m.         235344 d3dx11_42.dll
-a----      26/5/2010  11:41 a. m.         248672 d3dx11_43.dll
-a----        5/2/2005  7:45 p. m.        2222800 d3dx9_24.dll
-a----       18/3/2005  5:19 p. m.        2337488 d3dx9_25.dll
-a----       26/5/2005  3:34 p. m.        2297552 d3dx9_26.dll
-a----       22/7/2005  7:59 p. m.        2319568 d3dx9_27.dll
-a----       5/12/2005  6:09 p. m.        2323664 d3dx9_28.dll
-a----        3/2/2006  8:43 a. m.        2332368 d3dx9_29.dll
-a----      31/3/2006  12:40 p. m.        2388176 d3dx9_30.dll
-a----       28/9/2006  4:05 p. m.        2414360 d3dx9_31.dll
-a----      29/11/2006  1:06 p. m.        3426072 d3dx9_32.dll
-a----       12/3/2007  4:42 p. m.        3495784 d3dx9_33.dll
-a----       16/5/2007  4:45 p. m.        3497832 d3dx9_34.dll
-a----       19/7/2007  6:14 p. m.        3727720 d3dx9_35.dll
-a----      12/10/2007  3:14 p. m.        3734536 d3dx9_36.dll
-a----        5/3/2008  3:56 p. m.        3786760 D3DX9_37.dll
-a----       30/5/2008  2:11 p. m.        3850760 D3DX9_38.dll
-a----      10/7/2008  11:00 a. m.        3851784 D3DX9_39.dll
-a----      15/10/2008  6:22 a. m.        4379984 D3DX9_40.dll
-a----        9/3/2009  3:27 p. m.        4178264 D3DX9_41.dll
-a----        4/9/2009  5:29 p. m.        1892184 D3DX9_42.dll
-a----      26/5/2010  11:41 a. m.        1998168 D3DX9_43.dll
-a----        1/4/2024  3:22 a. m.          58880 d3dxof.dll
-a----        1/4/2024  3:22 a. m.           9216 dabapi.dll
-a----       14/3/2025  7:58 p. m.         273408 DaOtpCredentialProvider.dll
-a----        1/4/2024  3:22 a. m.          62464 dataclen.dll
-a----      17/6/2025  10:26 a. m.         293376 DataExchange.dll
-a----        1/4/2024  3:22 a. m.          81408 davclnt.dll
-a----        1/4/2024  3:22 a. m.          22528 davhlpr.dll
-a----       28/2/2025  8:24 a. m.         329728 DavSyncProvider.dll
-a----      13/8/2025  10:55 a. m.         876032 daxexec.dll
-a----      13/8/2025  10:55 a. m.         206336 dbgcore.dll
-a----        1/4/2024  3:22 a. m.        6097408 dbgeng.dll
-a----      17/6/2025  10:26 a. m.        1851808 dbghelp.dll
-a----        1/4/2024  3:22 a. m.         720896 DbgModel.dll
-a----        1/4/2024  3:22 a. m.         109568 dbnetlib.dll
-a----        1/4/2024  3:22 a. m.          19968 dbnmpntw.dll
-a----      18/5/2025  10:57 a. m.         105472 dccw.exe
-a----       28/2/2025  8:24 a. m.          12288 dciman32.dll
-a----        1/4/2024  3:22 a. m.          10752 dcomcnfg.exe
-a----      13/8/2025  10:55 a. m.        1671984 dcomp.dll
-a----        1/4/2024  3:22 a. m.          27056 DDACLSys.dll
-a----      13/8/2025  10:55 a. m.         321536 ddisplay.dll
-a----        1/4/2024  3:22 a. m.          41472 ddodiag.exe
-a----        1/4/2024  3:22 a. m.          11776 DDOIProxy.dll
-a----        1/4/2024  3:22 a. m.          42824 DDORes.dll
-a----      13/8/2025  10:55 a. m.         541696 ddraw.dll
-a----        8/7/2025  4:26 p. m.          43008 ddrawex.dll
-a----        1/4/2024  3:22 a. m.           4802 DefaultAccountTile.png
-a----        1/4/2024  3:22 a. m.          20240 DefaultDeviceManager.dll
-a----        1/4/2024  3:22 a. m.          22016 DefaultPrinterProvider.dll
-a----        1/4/2024  3:22 a. m.          25600 delegatorprovider.dll
-a----      18/5/2025  10:57 a. m.         202752 desk.cpl
-a----        1/4/2024  3:22 a. m.          41984 DesktopShellAppStateContract.dll
-a----        1/4/2024  3:22 a. m.         103392 DevDispItemProvider.dll
-a----       28/2/2025  8:24 a. m.         102416 devenum.dll
-a----      18/5/2025  10:57 a. m.         211832 deviceaccess.dll
-a----      18/5/2025  10:58 a. m.          79072 deviceassociation.dll
-a----      13/8/2025  10:55 a. m.         223232 DeviceCenter.dll
-a----      18/5/2025  10:58 a. m.          56320 DeviceCredential.dll
-a----        1/4/2024  3:22 a. m.          31232 DeviceDisplayStatusManager.dll
-a----      13/8/2025  10:55 a. m.        2534400 DeviceFlows.DataModel.dll
-a----      13/8/2025  10:55 a. m.         226304 devicengccredprov.dll
-a----       28/2/2025  8:24 a. m.         260096 DevicePairing.dll
-a----      17/6/2025  10:26 a. m.          93184 DevicePairingFolder.dll
-a----      18/5/2025  10:56 a. m.          21504 DevicePairingProxy.dll
-a----        1/4/2024  3:22 a. m.          90624 DevicePairingWizard.exe
-a----       28/2/2025  8:24 a. m.          76720 DeviceReactivation.dll
-a----      13/8/2025  10:55 a. m.          91136 DeviceSetupStatusProvider.dll
-a----        1/4/2024  3:22 a. m.          12800 DeviceUxRes.dll
-a----        1/4/2024  3:22 a. m.         145622 devmgmt.msc
-a----        8/7/2025  4:26 p. m.         863232 devmgr.dll
-a----        1/4/2024  3:22 a. m.         143032 devobj.dll
-a----       28/2/2025  8:24 a. m.          58368 devrtl.dll
-a----       14/3/2025  7:57 p. m.         102912 dfrgui.exe
-a----        1/4/2024  3:22 a. m.          45568 dfscli.dll
-a----       28/2/2025  8:24 a. m.        1205248 dfshim.dll
-a----        1/4/2024  3:22 a. m.          65536 DfsShlEx.dll
-a----      13/8/2025  10:55 a. m.          31632 dhcpcmonitor.dll
-a----      13/8/2025  10:55 a. m.         368016 dhcpcore.dll
-a----      13/8/2025  10:55 a. m.         257408 dhcpcore6.dll
-a----      13/8/2025  10:55 a. m.         103296 dhcpcsvc.dll
-a----      13/8/2025  10:55 a. m.          88448 dhcpcsvc6.dll
-a----        1/4/2024  3:22 a. m.         143360 dhcpsapi.dll
-a----       28/2/2025  8:24 a. m.          54272 diagnosticdataquery.dll
-a----      13/8/2025  10:55 a. m.          38824 DiagnosticDataSettings.dll
-a----        1/4/2024  3:22 a. m.          91648 DiagnosticInvoker.dll
-a----       28/2/2025  8:24 a. m.         169472 dialclient.dll
-a----      17/6/2025  10:27 a. m.          33280 dialer.exe
-a----       28/2/2025  8:24 a. m.          45056 DialogBlockerProc.dll
-a----      18/5/2025  10:57 a. m.         363520 DictationManager.dll
-a----      18/5/2025  10:57 a. m.         356864 difxapi.dll
-a----      13/8/2025  10:55 a. m.          90624 dimsjob.dll
-a----      18/5/2025  10:57 a. m.          62976 dimsroam.dll
-a----       28/2/2025  8:24 a. m.         141824 dinput.dll
-a----       28/2/2025  8:24 a. m.         176640 dinput8.dll
-a----        1/4/2024  3:22 a. m.          20992 Direct2DDesktop.dll
-a----      13/8/2025  10:55 a. m.         517096 directmanipulation.dll
-a----        1/4/2024  3:22 a. m.        5132720 directml.dll
-a----       14/3/2025  7:57 p. m.         107984 directsr.dll
-a----      13/8/2025  10:55 a. m.         344048 directxdatabasehelper.dll
-a----        1/4/2024  3:22 a. m.          47682 diskmgmt.msc
-a----        1/4/2024  3:22 a. m.         153600 diskpart.exe
-a----        1/4/2024  3:22 a. m.          22016 diskperf.exe
-a----        1/4/2024  3:22 a. m.          47616 diskusage.exe
-a----        1/4/2024  3:22 a. m.         237984 Dism.exe
-a----      13/8/2025  10:55 a. m.         934272 DismApi.dll
-a----      13/8/2025  10:55 a. m.         456192 DispBroker.dll
-a----       28/2/2025  8:24 a. m.          15360 dispex.dll
-a----        1/4/2024  3:22 a. m.         141312 Display.dll
-a----       14/3/2025  7:57 p. m.         112128 DisplayManager.dll
-a----        1/4/2024  3:22 a. m.          14336 djctq.rs
-a----        1/4/2024  3:22 a. m.          20800 dllhost.exe
-a----        1/4/2024  3:22 a. m.          11264 dllhst3g.exe
-a----        8/7/2025  4:26 p. m.         286720 dlnashext.dll
-a----       14/3/2025  7:57 p. m.           6656 DMAlertListener.ProxyStub.dll
-a----       14/3/2025  7:57 p. m.          55296 DmApiSetExtImplDesktop.dll
-a----      17/6/2025  10:26 a. m.           2560 DMAppsRes.dll
-a----      18/5/2025  10:57 a. m.          59392 dmband.dll
-a----       14/3/2025  7:57 p. m.         114688 dmcfgutils.dll
-a----      13/8/2025  10:55 a. m.         440112 dmcmnutils.dll
-a----        1/4/2024  3:22 a. m.          11776 dmcommandlineutils.dll
-a----       28/2/2025  8:24 a. m.          76800 dmcompos.dll
-a----      17/6/2025  10:26 a. m.         303616 dmdlgs.dll
-a----        1/4/2024  3:22 a. m.         216576 dmdskmgr.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres.dll
-a----      17/6/2025  10:26 a. m.           2560 dmdskres2.dll
-a----      13/8/2025  10:55 a. m.         894976 dmenrollengine.dll
-a----      18/5/2025  10:57 a. m.         233984 dmime.dll
-a----      17/6/2025  10:26 a. m.          22016 dmintf.dll
-a----        1/4/2024  3:22 a. m.          12288 dmiso8601utils.dll
-a----      17/6/2025  10:26 a. m.          66048 dmloader.dll
-a----       28/2/2025  8:24 a. m.          45568 dmocx.dll
-a----        1/4/2024  3:22 a. m.          24064 dmoleaututils.dll
-a----        1/4/2024  3:22 a. m.          34816 dmprocessxmlfiltered.dll
-a----       14/3/2025  7:57 p. m.          21504 dmpushproxy.dll
-a----       14/3/2025  7:57 p. m.        2986456 DMRCDecoder.dll
-a----      18/5/2025  10:57 a. m.         120832 dmscript.dll
-a----       28/2/2025  8:24 a. m.         123904 dmstyle.dll
-a----       28/2/2025  8:24 a. m.         117248 dmsynth.dll
-a----      17/6/2025  10:26 a. m.         148480 dmusic.dll
-a----      17/6/2025  10:26 a. m.          22016 dmutil.dll
-a----        1/4/2024  3:22 a. m.         159232 dmvdsitf.dll
-a----       28/2/2025  8:24 a. m.         115200 dmview.ocx
-a----      18/5/2025  10:57 a. m.         111104 dmxmlhelputils.dll
-a----      13/8/2025  10:55 a. m.         901832 dnsapi.dll
-a----      13/8/2025  10:55 a. m.         139672 dnscmmc.dll
-a----        1/4/2024  3:22 a. m.          36352 docprop.dll
-a----      13/8/2025  10:55 a. m.        1016024 DolbyDecMFT.dll
-a----      17/6/2025  10:26 a. m.          38264 DolbyDecMFT_redirect.dll
-a----        1/4/2024  3:22 a. m.          16896 doskey.exe
-a----      17/6/2025  10:26 a. m.         138240 dot3api.dll
-a----        1/4/2024  3:22 a. m.          56832 dot3cfg.dll
-a----      18/5/2025  10:57 a. m.          80896 dot3gpclnt.dll
-a----      13/8/2025  10:55 a. m.         300544 dot3gpui.dll
-a----       28/2/2025  8:24 a. m.          85504 dot3msm.dll
-a----        1/4/2024  3:22 a. m.         294912 dot3ui.dll
-a----        1/4/2024  3:22 a. m.          13824 dpapi.dll
-a----        1/4/2024  3:22 a. m.          73728 dpapimig.exe
-a----      18/5/2025  10:57 a. m.          70656 dpapiprovider.dll
-a----        1/4/2024  3:22 a. m.          77824 DpiScaling.exe
-a----       17/6/2025  3:46 p. m.          23040 dplaysvr.exe
-a----       17/6/2025  3:47 p. m.         226816 dplayx.dll
-a----       17/6/2025  3:47 p. m.          27136 dpmodemx.dll
-a----       17/6/2025  3:46 p. m.           5120 dpnaddr.dll
-a----       17/6/2025  3:47 p. m.          63488 dpnathlp.dll
-a----       17/6/2025  3:47 p. m.         401408 dpnet.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhpast.dll
-a----       17/6/2025  3:47 p. m.          10240 dpnhupnp.dll
-a----       17/6/2025  3:47 p. m.           5120 dpnlobby.dll
-a----       17/6/2025  3:47 p. m.          23040 dpnsvr.exe
-a----       17/6/2025  3:47 p. m.          48640 dpwsockx.dll
-a----        8/7/2025  4:26 p. m.         861072 dpx.dll
-a----        1/4/2024  3:22 a. m.          42496 DragDropExperienceDataExchangeDelegated.dll
-a----      17/6/2025  10:26 a. m.          68608 driverquery.exe
-a----        1/4/2024  3:22 a. m.          22016 drprov.dll
-a----      13/8/2025  10:55 a. m.         198656 drvsetup.dll
-a----      13/8/2025  10:55 a. m.        1215888 drvstore.dll
-a----       28/2/2025  8:24 a. m.          40448 dsauth.dll
-a----        1/4/2024  3:22 a. m.         144384 DscCoreConfProv.dll
-a----       28/2/2025  8:23 a. m.          42928 dsclient.dll
-a----      18/5/2025  10:57 a. m.         157184 dsdmo.dll
-a----        1/4/2024  3:22 a. m.         110080 dskquota.dll
-a----        1/4/2024  3:22 a. m.         199168 dskquoui.dll
-a----      17/6/2025  10:26 a. m.         458752 dsound.dll
-a----        1/4/2024  3:22 a. m.          23552 dsparse.dll
-a----        1/4/2024  3:22 a. m.         153088 dsprop.dll
-a----       28/2/2025  8:23 a. m.         154112 dsquery.dll
-a----      13/8/2025  10:55 a. m.        1270640 dsreg.dll
-a----        1/4/2024  3:22 a. m.          26328 dsrole.dll
-a----        1/4/2024  3:24 a. m.         215943 dssec.dat
-a----        1/4/2024  3:22 a. m.          49664 dssec.dll
-a----      17/6/2025  10:26 a. m.         138992 dssenh.dll
-a----        1/4/2024  3:22 a. m.         136192 Dsui.dll
-a----        1/4/2024  3:22 a. m.          73728 dsuiext.dll
-a----      17/6/2025  10:26 a. m.          48128 dswave.dll
-a----      18/5/2025  10:58 a. m.         105472 dtdump.exe
-a----      17/6/2025  10:26 a. m.          77312 dtsh.dll
-a----      17/6/2025  10:26 a. m.        1474560 dui70.dll
-a----      13/8/2025  10:55 a. m.         544768 duser.dll
-a----        1/4/2024  3:22 a. m.          42496 dusmapi.dll
-a----        1/4/2024  3:22 a. m.          12800 dvdplay.exe
-a----      13/8/2025  10:55 a. m.         152456 dwmapi.dll
-a----        8/7/2025  4:26 p. m.        2143744 DWrite.dll
-a----      18/5/2025  10:57 a. m.         206848 DWWIN.EXE
-a----      13/8/2025  10:55 a. m.         235648 DXCore.dll
-a----      13/8/2025  10:55 a. m.         307200 dxdiag.exe
-a----      13/8/2025  10:55 a. m.         432640 dxdiagn.dll
-a----      13/8/2025  10:55 a. m.        1061528 dxgi.dll
-a----       12/3/2025  3:26 a. m.          97280 DXGIDebug.dll
-a----        1/4/2024  3:22 a. m.        1155504 dxilconv.dll
-a----      17/6/2025  10:26 a. m.           5632 dxmasf.dll
-a----        1/4/2024  3:22 a. m.         256000 DxpTaskSync.dll
-a----        1/4/2024  3:22 a. m.         403968 dxtmsft.dll
-a----        1/4/2024  3:22 a. m.         268800 dxtrans.dll
-a----      17/6/2025  10:26 a. m.         134392 dxva2.dll
-a----        8/7/2025  4:26 p. m.         270336 eapp3hst.dll
-a----      18/5/2025  10:57 a. m.         217088 eappcfg.dll
-a----       28/2/2025  8:24 a. m.          87552 eappgnui.dll
-a----      13/8/2025  10:55 a. m.         307712 eapphost.dll
-a----       28/2/2025  8:24 a. m.          67584 eappprxy.dll
-a----        8/7/2025  4:26 p. m.          81920 eapprovp.dll
-a----      13/8/2025  10:55 a. m.         224768 eapputil.dll
-a----        8/7/2025  4:26 p. m.         132608 eapsimextdesktop.dll
-a----        8/7/2025  4:26 p. m.         127488 EapTeapConfig.dll
-a----        1/4/2024  3:22 a. m.          85504 EapTeapExt.dll
-a----      13/8/2025  10:55 a. m.         283136 EaseOfAccessDialog.exe
-a----      13/8/2025  10:55 a. m.         147456 easwrt.dll
-a----      13/8/2025  10:55 a. m.       20147712 edgehtml.dll
-a----      13/8/2025  10:55 a. m.         373248 edgeIso.dll
-a----       14/3/2025  7:58 p. m.         728576 EdgeManager.dll
-a----        8/7/2025  4:26 p. m.          92672 EditBufferTestHook.dll
-a----       28/2/2025  8:24 a. m.         219624 EditionUpgradeHelper.dll
-a----      18/5/2025  10:58 a. m.         254176 EditionUpgradeManagerObj.dll
-a----       28/2/2025  8:23 a. m.         117248 edpauditapi.dll
-a----       28/2/2025  8:23 a. m.          56320 edpnotify.exe
-a----       28/2/2025  8:23 a. m.         103424 edputil.dll
-a----       28/2/2025  8:23 a. m.         109056 efsadu.dll
-a----        8/7/2025  4:26 p. m.          74752 efsext.dll
-a----        1/4/2024  3:22 a. m.          12800 efsui.exe
-a----        1/4/2024  3:22 a. m.         107520 efsutil.dll
-a----        8/7/2025  4:26 p. m.         593920 efswrt.dll
-a----       28/2/2025  8:24 a. m.         119296 EhStorAPI.dll
-a----        1/4/2024  3:22 a. m.         121344 EhStorAuthn.exe
-a----        1/4/2024  3:22 a. m.         108032 EhStorPwdMgr.dll
-a----        1/4/2024  3:22 a. m.         185344 els.dll
-a----       28/2/2025  8:24 a. m.          62976 ELSCore.dll
-a----        1/4/2024  3:22 a. m.         122368 elshyph.dll
-a----       14/3/2025  7:58 p. m.         593920 elslad.dll
-a----       28/2/2025  8:24 a. m.          25088 elsTrans.dll
-a----       28/2/2025  8:24 a. m.         758272 EmailApis.dll
-a----        1/4/2024  3:22 a. m.          43520 embeddedmodesvcapi.dll
-a----        1/4/2024  3:22 a. m.          27136 encapi.dll
-a----      18/5/2025  10:57 a. m.          44544 enrollmentapi.dll
-a----        1/4/2024  3:22 a. m.          13312 EnterpriseAppMgmtClient.dll
-a----      18/5/2025  10:57 a. m.          90112 enterpriseresourcemanager.dll
-a----        1/4/2024  3:22 a. m.          72192 eqossnap.dll
-a----        1/4/2024  3:22 a. m.         148992 ErrorDetails.dll
-a----        1/4/2024  3:22 a. m.          41472 ErrorDetailsCore.dll
-a----      18/5/2025  10:57 a. m.         352256 es.dll
-a----      18/5/2025  10:57 a. m.          40448 EsdSip.dll
-a----      18/5/2025  10:57 a. m.        3607552 esent.dll
-a----        1/4/2024  3:22 a. m.          68096 esentprf.dll
-a----      18/5/2025  10:57 a. m.         762368 esentutl.exe
-a----      18/5/2025  10:57 a. m.         623616 esevss.dll
-a----        1/4/2024  3:22 a. m.          30208 esrb.rs
-a----        1/4/2024  3:22 a. m.           2560 ETWCoreUIComponentsResources.dll
-a----        1/4/2024  3:22 a. m.          94208 ETWESEProviderResources.dll
-a----        1/4/2024  3:22 a. m.          41984 EtwRundown.dll
-a----        1/4/2024  3:22 a. m.         314880 eudcedit.exe
-a----        1/4/2024  3:22 a. m.          23552 eventcls.dll
-a----      17/6/2025  10:26 a. m.          34816 eventcreate.exe
-a----        1/4/2024  3:22 a. m.          17363 EventViewer_EventDetails.xsl
-a----       28/2/2025  8:24 a. m.          81408 eventvwr.exe
-a----        1/4/2024  3:22 a. m.         145127 eventvwr.msc
-a----      17/6/2025  10:26 a. m.         577024 evr.dll
-a----      18/5/2025  10:57 a. m.         300680 ExecModelClient.dll
-a----        1/4/2024  3:22 a. m.          29184 execmodelproxy.dll
-a----        1/4/2024  3:22 a. m.          39936 expand.exe
-a----      13/8/2025  10:55 a. m.        2701312 explorer.exe
-a----      13/8/2025  10:55 a. m.        2141696 ExplorerFrame.dll
-a----        1/4/2024  3:22 a. m.         380957 expsrv.dll
-a----       28/2/2025  8:24 a. m.         221184 ExSMime.dll
-a----        1/4/2024  3:22 a. m.          32256 extrac32.exe
-a----       28/2/2025  8:24 a. m.          19456 ExtrasXmlParser.dll
-a----        1/4/2024  3:22 a. m.           8704 f3ahvoas.dll
-a----        1/4/2024  3:22 a. m.          12288 FamilySafetyExt.dll
-a----      13/8/2025  10:55 a. m.         446304 Faultrep.dll
-a----        1/4/2024  3:22 a. m.          23040 fc.exe
-a----      13/8/2025  10:55 a. m.         614400 fcon.dll
-a----      13/8/2025  10:55 a. m.         116224 fdBth.dll
-a----        1/4/2024  3:22 a. m.          10240 fdBthProxy.dll
-a----        1/4/2024  3:22 a. m.          28160 FdDevQuery.dll
-a----       28/2/2025  8:23 a. m.         137728 fde.dll
-a----        1/4/2024  3:22 a. m.         134656 fdeploy.dll
-a----        1/4/2024  3:22 a. m.          49664 fdPnp.dll
-a----       28/2/2025  8:24 a. m.         169472 fdprint.dll
-a----        1/4/2024  3:22 a. m.          23040 fdProxy.dll
-a----      13/8/2025  10:54 a. m.         136192 fdSSDP.dll
-a----        1/4/2024  3:22 a. m.          93184 fdWCN.dll
-a----        1/4/2024  3:22 a. m.          25600 fdWNet.dll
-a----      18/5/2025  10:56 a. m.         131584 fdWSD.dll
-a----        8/7/2025  4:26 p. m.         224256 feclient.dll
-a----       28/2/2025  8:23 a. m.          54784 ffbroker.dll
-a----      13/8/2025  10:55 a. m.         285184 fidocredprov.dll
-a----       28/2/2025  8:24 a. m.         297984 filemgmt.dll
-a----        1/4/2024  3:22 a. m.          15360 find.exe
-a----        1/4/2024  3:22 a. m.          55808 findnetprinters.dll
-a----        1/4/2024  3:22 a. m.          31232 findstr.exe
-a----       28/2/2025  8:24 a. m.          13824 finger.exe
-a----      18/5/2025  10:58 a. m.         112128 fingerprintcredential.dll
-a----      13/8/2025  10:55 a. m.         521728 FirewallAPI.dll
-a----      18/5/2025  10:58 a. m.         305152 FirewallControlPanel.dll
-a----       28/2/2025  8:24 a. m.          19968 fixmapi.exe
-a----      13/8/2025  10:55 a. m.         997360 FlightSettings.dll
-a----        1/4/2024  3:22 a. m.          29528 fltLib.dll
-a----       28/2/2025  8:24 a. m.          26112 fltMC.exe
-a----      18/5/2025  10:57 a. m.         102856 fmifs.dll
-a----        1/4/2024  3:22 a. m.         167936 fms.dll
-a----        1/4/2024  3:22 a. m.         110592 Fondue.exe
-a----      13/8/2025  10:55 a. m.         911360 fontext.dll
-a----      13/8/2025  10:55 a. m.          50688 FontGlyphAnimator.dll
-a----       28/2/2025  8:24 a. m.         103424 fontsub.dll
-a----        1/4/2024  3:22 a. m.         116736 fontview.exe
-a----        1/4/2024  3:22 a. m.          41472 forfiles.exe
-a----        1/4/2024  3:22 a. m.          42496 format.com
-a----        1/4/2024  3:22 a. m.          37888 fpb.rs
-a----        1/4/2024  3:22 a. m.          97280 fphc.dll
-a----        1/4/2024  3:22 a. m.         199168 framedyn.dll
-a----      17/6/2025  10:27 a. m.         240640 framedynos.dll
-a----      13/8/2025  10:55 a. m.         564736 FrameServerClient.dll
-a----      13/8/2025  10:55 a. m.         286720 FrameServerMonitorClient.dll
-a----        1/4/2024  3:22 a. m.          69632 frprov.dll
-a----        1/4/2024  3:22 a. m.         144909 fsmgmt.msc
-a----      17/6/2025  10:26 a. m.         134656 fsquirt.exe
-a----      13/8/2025  10:55 a. m.         458240 fstx.dll
-a----        1/4/2024  3:22 a. m.         203696 fsutil.exe
-a----      13/8/2025  10:55 a. m.          27648 fsutilext.dll
-a----       28/2/2025  8:24 a. m.          54784 ftp.exe
-a----      18/5/2025  10:56 a. m.         153600 fundisc.dll
-a----      13/8/2025  10:55 a. m.        1071616 fveapi.dll
-a----      13/8/2025  10:55 a. m.         617472 fveapibase.dll
-a----       28/2/2025  8:24 a. m.          33792 fvecerts.dll
-a----      18/5/2025  10:58 a. m.         230912 fwbase.dll
-a----       28/2/2025  8:24 a. m.          55296 fwcfg.dll
-a----      13/8/2025  10:55 a. m.         333824 fwpolicyiomgr.dll
-a----      13/8/2025  10:55 a. m.         383488 FWPUCLNT.DLL
-a----      18/5/2025  10:57 a. m.         253952 FXSAPI.dll
-a----      18/5/2025  10:57 a. m.         108544 FXSCOM.dll
-a----      18/5/2025  10:57 a. m.         550912 FXSCOMEX.dll
-a----      18/5/2025  10:57 a. m.          65536 FXSEXT32.dll
-a----       28/2/2025  8:24 a. m.         925696 FXSRESM.dll
-a----      18/5/2025  10:57 a. m.         135168 FXSXP32.dll
-a----       28/2/2025  8:24 a. m.          52736 g711codc.ax
-a----       28/2/2025  8:24 a. m.         249856 GameBarPresenceWriter.exe
-a----       28/2/2025  8:24 a. m.          17408 GameBarPresenceWriter.proxy.dll
-a----        1/4/2024  3:22 a. m.          12800 GameChatOverlayExt.dll
-a----       14/3/2025  7:58 p. m.         110592 GameChatTranscription.dll
-a----      13/8/2025  10:55 a. m.         275800 GameInput.dll
-a----      13/8/2025  10:55 a. m.          83456 gamemode.dll
-a----      18/5/2025  10:58 a. m.         967168 GamePanel.exe
-a----       28/2/2025  8:24 a. m.          18944 GamePanelExternalHook.dll
-a----        1/4/2024  3:22 a. m.          20480 gameux.dll
-a----        1/4/2024  3:22 a. m.         123392 gamingtcui.dll
-a----        1/4/2024  3:22 a. m.          24006 gb2312.uce
-a----       28/2/2025  8:24 a. m.         125440 gcdef.dll
-a----      13/8/2025  10:55 a. m.         136952 gdi32.dll
-a----      13/8/2025  10:55 a. m.         982440 gdi32full.dll
-a----      13/8/2025  10:55 a. m.        1551872 GdiPlus.dll
-a----      17/6/2025  10:26 a. m.         115712 genpix.dll
-a----       28/2/2025  8:24 a. m.          64000 Geocommon.dll
-a----      13/8/2025  10:55 a. m.         390656 Geolocation.dll
-a----        1/4/2024  3:22 a. m.          67072 getmac.exe
-a----        1/4/2024  3:22 a. m.           9216 getuname.dll
-a----        1/4/2024  3:22 a. m.         406016 glmf32.dll
-a----      13/8/2025  10:55 a. m.         156160 globinputhost.dll
-a----        1/4/2024  3:22 a. m.         254976 glu32.dll
-a----      18/5/2025  10:58 a. m.          74240 gmsaclient.dll
-a----       31/3/2024  3:23 p. m.         276800 gnsdk_fp.dll
-a----       28/2/2025  8:24 a. m.         120832 gpapi.dll
-a----      13/8/2025  10:55 a. m.         588800 gpedit.dll
-a----       1/4/2024  12:30 p. m.         147439 gpedit.msc
-a----      13/8/2025  10:55 a. m.         668672 gpprefcl.dll
-a----       28/2/2025  8:24 a. m.          32768 gpprnext.dll
-a----      13/8/2025  10:55 a. m.         277504 gpresult.exe
-a----       1/4/2024  12:30 p. m.          44544 gpscript.dll
-a----       1/4/2024  12:30 p. m.          40960 gpscript.exe
-a----        1/4/2024  3:22 a. m.          21504 gptext.dll
-a----       14/3/2025  7:58 p. m.          26624 gpupdate.exe
-a----      13/8/2025  10:55 a. m.         213504 GraphicsCapture.dll
-a----        1/4/2024  3:22 a. m.          17920 grb.rs
-a----        1/4/2024  3:22 a. m.          17920 grpconv.exe
-a----        1/4/2024  3:22 a. m.          68096 hbaapi.dll
-a----        1/4/2024  3:22 a. m.          50688 hcproviders.dll
-a----        1/4/2024  3:22 a. m.          47992 HdcpHandler.dll
-a----        1/4/2024  3:22 a. m.         374272 hdwwiz.cpl
-a----        1/4/2024  3:22 a. m.          59904 hdwwiz.exe
-a----      17/6/2025  10:26 a. m.         296448 HeatCore.dll
-a----        1/4/2024  3:22 a. m.          10240 help.exe
-a----        1/4/2024  3:22 a. m.          55296 HelpPaneProxy.dll
-a----      18/5/2025  10:57 a. m.         166400 hgcpl.dll
-a----       14/3/2025  7:58 p. m.          16896 hh.exe
-a----      13/8/2025  10:55 a. m.         655360 hhctrl.ocx
-a----       14/3/2025  7:58 p. m.          46080 hhsetup.dll
-a----        1/4/2024  3:22 a. m.          27648 hid.dll
-a----        1/4/2024  3:22 a. m.          32768 hidphone.tsp
-a----        8/7/2025  4:26 p. m.          41472 hidserv.dll
-a----      18/5/2025  10:57 a. m.         129536 hlink.dll
-a----      18/5/2025  10:58 a. m.          70144 hmkd.dll
-a----       14/3/2025  7:58 p. m.         422040 hnetcfg.dll
-a----       14/3/2025  7:58 p. m.         230464 HNetCfgClient.dll
-a----        1/4/2024  3:22 a. m.          48640 hnetmon.dll
-a----       28/2/2025  8:24 a. m.          12288 HOSTNAME.EXE
-a----      17/6/2025  10:26 a. m.         110080 HrtfApo.dll
-a----       28/2/2025  8:24 a. m.        2381672 HrtfDspCpu.dll
-a----       28/2/2025  8:24 a. m.         342528 html.iec
-a----      13/8/2025  10:55 a. m.          59976 httpapi.dll
-a----       28/2/2025  8:24 a. m.          36352 htui.dll
-a----      18/5/2025  10:57 a. m.          97224 HvsiManagementApi.dll
-a----        1/4/2024  3:22 a. m.          22016 IA2ComProxy.dll
-a----        1/4/2024  3:22 a. m.         197632 iac25_32.ax
-a----       28/2/2025  8:24 a. m.          31232 ias.dll
-a----       28/2/2025  8:24 a. m.          75776 iasacct.dll
-a----        1/4/2024  3:22 a. m.          61952 iasads.dll
-a----        1/4/2024  3:22 a. m.          64512 iasdatastore.dll
-a----       28/2/2025  8:24 a. m.          84992 iashlpr.dll
-a----        1/4/2024  3:22 a. m.         606000 IasMigPlugin.dll
-a----       28/2/2025  8:24 a. m.         113664 iasnap.dll
-a----       28/2/2025  8:24 a. m.          50688 iaspolcy.dll
-a----       28/2/2025  8:24 a. m.         206848 iasrad.dll
-a----        1/4/2024  3:22 a. m.         140800 iasrecst.dll
-a----       28/2/2025  8:24 a. m.         212992 iassam.dll
-a----        1/4/2024  3:22 a. m.         361984 iassdo.dll
-a----       28/2/2025  8:24 a. m.         154112 iassvcs.dll
-a----       28/2/2025  8:24 a. m.          30720 icacls.exe
-a----        1/4/2024  3:22 a. m.          90624 iccvid.dll
-a----       28/2/2025  8:24 a. m.         232448 icm32.dll
-a----        1/4/2024  3:22 a. m.           2560 icmp.dll
-a----       28/2/2025  8:24 a. m.          22016 icmui.dll
-a----        1/4/2024  3:22 a. m.          12800 IconCodecService.dll
-a----       28/2/2025  8:24 a. m.          79360 icsigd.dll
-a----       28/2/2025  8:24 a. m.          23848 icsunattend.exe
-ar---      18/5/2025  10:57 a. m.        2183816 icu.dll
-ar---       28/2/2025  8:24 a. m.          24576 icuin.dll
-ar---       28/2/2025  8:24 a. m.          29184 icuuc.dll
-a----      18/5/2025  10:57 a. m.         114176 IdCtrls.dll
-a----        1/4/2024  3:22 a. m.          60458 ideograf.uce
-a----        1/4/2024  3:22 a. m.         128512 IDStore.dll
-a----       28/2/2025  8:24 a. m.         124416 IEAdvpack.dll
-a----       28/2/2025  8:24 a. m.         756736 ieapfltr.dll
-a----       28/2/2025  8:24 a. m.         350208 iedkcs32.dll
-a----      13/8/2025  10:55 a. m.        6657536 ieframe.dll
-a----      17/6/2025  10:26 a. m.          65536 iemigplugin.dll
-a----       28/2/2025  8:24 a. m.         128512 iepeers.dll
-a----      18/5/2025  10:57 a. m.         289792 ieproxy.dll
-a----        1/4/2024  3:22 a. m.          37888 IEProxyDesktop.dll
-a----       28/2/2025  8:24 a. m.          41472 iernonce.dll
-a----      13/8/2025  10:55 a. m.        2374408 iertutil.dll
-a----       28/2/2025  8:24 a. m.          72704 iesetup.dll
-a----        1/4/2024  3:22 a. m.          40448 iesysprep.dll
-a----      13/8/2025  10:55 a. m.         542208 ieui.dll
-a----        1/4/2024  3:22 a. m.           3329 ieuinit.inf
-a----        1/4/2024  3:22 a. m.          63488 ieUnatt.exe
-a----      13/8/2025  10:55 a. m.         158720 iexpress.exe
-a----        1/4/2024  3:22 a. m.          27648 ifmon.dll
-a----        1/4/2024  3:22 a. m.         198960 ifsutil.dll
-a----        1/4/2024  3:22 a. m.          14848 ifsutilx.dll
-a----        1/4/2024  3:22 a. m.          34720 imaadp32.acm
-a----      17/6/2025  10:26 a. m.         102864 imagehlp.dll
-a----        8/7/2025  4:26 p. m.           2560 imageres.dll
-a----        1/4/2024  3:22 a. m.           2560 imagesp1.dll
-a----        1/4/2024  3:22 a. m.         118784 imapi.dll
-a----        1/4/2024  3:22 a. m.         429056 imapi2.dll
-a----        1/4/2024  3:22 a. m.         781824 imapi2fs.dll
-a----      18/5/2025  10:57 a. m.          87040 ime_textinputhelpers.dll
-a----       28/2/2025  8:24 a. m.          46080 imgutil.dll
-a----        8/7/2025  4:26 p. m.         145200 imm32.dll
-a----        8/7/2025  4:26 p. m.         205824 IndexedDbLegacy.dll
-a----      13/8/2025  10:55 a. m.         954880 inetcomm.dll
-a----      13/8/2025  10:55 a. m.         482816 inetcpl.cpl
-a----        1/4/2024  3:22 a. m.          54272 inetmib1.dll
-a----       28/2/2025  8:24 a. m.          84992 INETRES.dll
-a----        1/4/2024  3:22 a. m.          12800 InfDefaultInstall.exe
-a----       28/2/2025  8:24 a. m.         229888 InkEd.dll
-a----      17/6/2025  10:27 a. m.         726016 InkObjCore.dll
-a----      13/8/2025  10:55 a. m.         356240 input.dll
-a----      13/8/2025  10:55 a. m.        1514920 InputHost.dll
-a----      13/8/2025  10:55 a. m.         134144 InputInjectionBroker.dll
-a----      13/8/2025  10:55 a. m.         702976 InputSwitch.dll
-a----      17/6/2025  10:26 a. m.          99840 InputSwitchToastHandler.exe
-a----        1/4/2024  3:22 a. m.         101376 inseng.dll
-a----      13/8/2025  10:55 a. m.        2309120 InstallService.dll
-a----      13/8/2025  10:55 a. m.         358400 InstallServiceTasks.dll
-a----      17/6/2025  10:27 a. m.           9216 instnm.exe
-a----      13/8/2025  10:55 a. m.          34314 IntegratedServicesRegionPolicySet.json
-a----        1/4/2024  6:57 p. m.         573640 IntelControlLib32.dll
-a----        1/4/2024  6:57 p. m.         480832 intel_gfx_api-x86.dll
-a----      18/5/2025  10:57 a. m.         186880 intl.cpl
-a----      17/6/2025  10:26 a. m.           2560 iologmsg.dll
-a----      13/8/2025  10:55 a. m.          33792 ipconfig.exe
-a----      13/8/2025  10:55 a. m.         147808 IPHLPAPI.DLL
-a----        1/4/2024  3:22 a. m.          36624 IpNatHlpClient.dll
-a----       28/2/2025  8:24 a. m.           2560 iprop.dll
-a----        8/7/2025  4:26 p. m.           9728 iprtprio.dll
-a----        8/7/2025  4:26 p. m.         528384 iprtrmgr.dll
-a----        1/4/2024  3:22 a. m.         335872 ipsecsnp.dll
-a----       28/2/2025  8:24 a. m.         460800 ipsmsnap.dll
-a----        1/4/2024  3:22 a. m.          11264 ir32_32.dll
-a----        1/4/2024  3:22 a. m.         197632 ir32_32original.dll
-a----        1/4/2024  3:22 a. m.          11776 ir41_32.ax
-a----        1/4/2024  3:22 a. m.         839680 ir41_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qc.dll
-a----        1/4/2024  3:22 a. m.         120320 ir41_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir41_qcx.dll
-a----        1/4/2024  3:22 a. m.         338432 ir41_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          11776 ir50_32.dll
-a----        1/4/2024  3:22 a. m.         746496 ir50_32original.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qc.dll
-a----        1/4/2024  3:22 a. m.         200192 ir50_qcoriginal.dll
-a----        1/4/2024  3:22 a. m.          11264 ir50_qcx.dll
-a----        1/4/2024  3:22 a. m.         183808 ir50_qcxoriginal.dll
-a----        1/4/2024  3:22 a. m.          42944 iri.dll
-a----        1/4/2024  3:22 a. m.          29184 irprops.cpl
-a----       28/2/2025  8:24 a. m.          44544 iscsicli.exe
-a----       28/2/2025  8:24 a. m.          88064 iscsicpl.dll
-a----       28/2/2025  8:24 a. m.          10752 iscsicpl.exe
-a----       28/2/2025  8:24 a. m.          56320 iscsidsc.dll
-a----       28/2/2025  8:24 a. m.          10240 iscsied.dll
-a----       28/2/2025  8:24 a. m.          29696 iscsium.dll
-a----       28/2/2025  8:24 a. m.          69120 iscsiwmi.dll
-a----       28/2/2025  8:24 a. m.          98304 iscsiwmiv2.dll
-a----       28/2/2025  8:24 a. m.         112640 isoburn.exe
-a----       28/2/2025  8:24 a. m.         162304 itircl.dll
-a----      13/8/2025  10:55 a. m.         206848 itss.dll
-a----        1/4/2024  3:22 a. m.         146944 ivfsrc.ax
-a----        1/4/2024  3:22 a. m.          51712 iyuv_32.dll
-a----        1/4/2024  3:22 a. m.          19456 JavaScriptCollectionAgent.dll
-a----        1/4/2024  2:21 a. m.         273936 JHI.dll
-a----        1/4/2024  3:22 a. m.          51200 joinproviderol.dll
-a----      18/5/2025  10:57 a. m.         165376 joinutil.dll
-a----        1/4/2024  3:22 a. m.          92160 joy.cpl
-a----       28/2/2025  8:24 a. m.         518144 JpMapControl.dll
-a----      13/8/2025  10:55 a. m.         862208 jscript.dll
-a----      13/8/2025  10:55 a. m.        3860480 jscript9.dll
-a----      18/5/2025  10:58 a. m.         589824 jscript9diag.dll
-a----      13/8/2025  10:55 a. m.        4217856 jscript9Legacy.dll
-a----        8/7/2025  4:26 p. m.          15032 jsproxy.dll
-a----        1/4/2024  3:22 a. m.           6948 kanji_1.uce
-a----        1/4/2024  3:22 a. m.           8484 kanji_2.uce
-a----       28/2/2025  8:24 a. m.           7680 kbd101.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101a.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd101b.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbd101c.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbd103.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbd106.dll
-a----       28/2/2025  8:24 a. m.           7680 kbd106n.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDA1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDA2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDA3.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDADLM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDAL.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDARME.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdarmph.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdarmty.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDARMW.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdax2.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDAZE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZEL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDAZST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBASH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBENE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBGPH1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDBHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBLR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBUG.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDBULG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCA.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDCAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDCHER.DLL
-a----       28/2/2025  8:24 a. m.          16896 KBDCHERP.DLL
-a----       28/2/2025  8:24 a. m.          10752 KBDCMK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCR.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDCZ2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDDIV2.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDDV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDDZO.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDES.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDEST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDFA.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdfar.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDFC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFI.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDFI1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFR.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNA.DLL
-a----       28/2/2025  8:24 a. m.          13312 KBDFRNB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDFTHRK.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGAE.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDGEO.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdgeoer.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeome.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdgeooa.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdgeoqw.dll
-a----       28/2/2025  8:24 a. m.           8192 KBDGKL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDGR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGR1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE1.DLL
-a----       28/2/2025  8:24 a. m.          20480 KBDGRE2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDGRLND.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDGTHC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHAU.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHAW.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHE.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE220.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHE319.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDHEB.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdhebl3.dll
-a----       28/2/2025  8:24 a. m.           7680 kbdhebsi.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHELA3.DLL
-a----       28/2/2025  8:24 a. m.           9728 KBDHEPT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDHU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDHU1.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdibm02.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDIBO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINASA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINBE2.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINBEN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINDEV.DLL
-a----       28/2/2025  8:24 a. m.           9216 KBDINEN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINGUJ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINHIN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINKAN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINMAL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINMAR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINPUN.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDINTAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDINTEL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDINUK2.DLL
-a----      18/5/2025  10:57 a. m.           8704 KBDINUK3.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIR.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDIT142.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDIULAT.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDJAV.DLL
-a----      17/6/2025  10:26 a. m.          14336 KBDJPN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKAZ.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDKHMR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKNI.DLL
-a----      17/6/2025  10:26 a. m.          13824 KBDKOR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDKURD.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDKYR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLAO.DLL
-a----       28/2/2025  8:24 a. m.           7168 kbdlisub.dll
-a----       28/2/2025  8:24 a. m.           7168 kbdlisus.dll
-a----       28/2/2025  8:24 a. m.           8192 kbdlk41a.dll
-a----       28/2/2025  8:24 a. m.           6656 KBDLT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLT2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDLV.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDLV1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDLVST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMACST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMAORI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMLT47.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMLT48.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMON.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONMO.DLL
-a----      18/5/2025  10:57 a. m.           7168 KBDMONS2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDMONST.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDMYAN.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNE.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec.DLL
-a----       28/2/2025  8:24 a. m.           8192 kbdnec95.DLL
-a----       28/2/2025  8:24 a. m.          10240 kbdnecat.DLL
-a----       28/2/2025  8:24 a. m.           8704 kbdnecnt.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDNEPR.DLL
-a----       28/2/2025  8:24 a. m.           6656 kbdnko.dll
-a----       28/2/2025  8:24 a. m.           7168 KBDNO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNO1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDNSO.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDNTL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOGHAM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLCH.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOLDIT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDOSM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDPASH.DLL
-a----       28/2/2025  8:24 a. m.           7680 kbdphags.dll
-a----       28/2/2025  8:24 a. m.           7680 KBDPL.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPL1.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDPO.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDRO.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROPR.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDROST.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDRU.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDRU1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDRUM.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSG.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSL.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSL1.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSFI.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDSMSNO.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDSN1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSORA.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSOREX.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSORS1.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDSORST.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSP.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSW.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDSW09.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDSYR2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAILE.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTAJIK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTAT.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH0.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH2.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTH3.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTIFI2.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRC.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTIPRD.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDTT102.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUF.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTUQ.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDTURME.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDTZM.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUGHR1.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUK.DLL
-a----       28/2/2025  8:24 a. m.           8192 KBDUKX.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDUR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUR1.DLL
-a----       28/2/2025  8:24 a. m.           6656 KBDURDU.DLL
-a----      17/6/2025  10:26 a. m.           8192 KBDUS.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSA.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUSR.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDUSX.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDUZB.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDVNTC.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDWOL.DLL
-a----       28/2/2025  8:24 a. m.           7168 KBDYAK.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYBA.DLL
-a----       28/2/2025  8:24 a. m.           7680 KBDYCC.DLL
-a----       28/2/2025  8:24 a. m.           8704 KBDYCL.DLL
-a----      13/8/2025  10:55 a. m.         145168 kerb3961.dll
-a----      13/8/2025  10:55 a. m.         165376 KerbClientShared.dll
-a----      13/8/2025  10:55 a. m.        1042432 kerberos.dll
-a----      13/8/2025  10:55 a. m.          74968 kernel.appcore.dll
-a----      13/8/2025  10:55 a. m.         683216 kernel32.dll
-a----      13/8/2025  10:55 a. m.        2917264 KernelBase.dll
-a----       1/4/2024  12:30 p. m.          36272 KeyboardFilterCore.dll
-a----       1/4/2024  12:30 p. m.          51632 KeyboardFilterShim.dll
-a----       28/2/2025  8:24 a. m.          60416 KeyCredMgr.dll
-a----       28/2/2025  8:24 a. m.          69632 keyiso.dll
-a----        1/4/2024  3:22 a. m.          47104 keymgr.dll
-a----        1/4/2024  3:22 a. m.          39424 kmddsp.tsp
-a----        1/4/2024  3:22 a. m.          12876 korean.uce
-a----       28/2/2025  8:24 a. m.         276912 ksproxy.ax
-a----       28/2/2025  8:24 a. m.         104392 kstvtune.ax
-a----        1/4/2024  3:22 a. m.          23712 ksuser.dll
-a----       28/2/2025  8:24 a. m.         126896 Kswdmcap.ax
-a----        1/4/2024  3:22 a. m.          67488 ksxbar.ax
-a----        1/4/2024  3:22 a. m.          15872 ktmutil.exe
-a----        1/4/2024  3:22 a. m.          21504 ktmw32.dll
-a----        1/4/2024  3:22 a. m.          64000 l2gpstore.dll
-a----        1/4/2024  3:22 a. m.          62976 l2nacp.dll
-a----       1/4/2024  12:30 p. m.          74752 l3codeca.acm
-a----       1/4/2024  12:30 p. m.         196096 l3codecp.acm
-a----        1/4/2024  3:22 a. m.          15872 label.exe
-a----        8/7/2025  4:26 p. m.         144896 LampArray.dll
-a----      18/5/2025  10:57 a. m.         205112 LanguageOverlayUtil.dll
-a----       1/4/2024  12:30 p. m.           9216 LAPRXY.DLL
-a----      18/5/2025  10:57 a. m.          10752 LaunchTM.exe
-a----        8/7/2025  4:26 p. m.          54272 LaunchWinApp.exe
-a----        1/4/2024  3:22 a. m.         211938 lcphrase.tbl
-a----        1/4/2024  3:22 a. m.          24114 lcptr.tbl
-a----        1/4/2024  6:58 p. m.         738000 libmfxhw32.dll
-a----      20/10/2024  3:58 p. m.        1321016 libomp140.i386.dll
-a----      20/10/2024  3:58 p. m.        1320992 libomp140d.i386.dll
-a----        1/4/2024  6:58 p. m.         668584 libvpl.dll
-a----      13/8/2025  10:55 a. m.         951208 LicenseManager.dll
-a----       28/2/2025  8:24 a. m.          94720 LicenseManagerApi.dll
-a----      18/5/2025  10:58 a. m.         505344 LicensingDiagSpp.dll
-a----      13/8/2025  10:55 a. m.         701840 LicensingWinRT.dll
-a----        1/4/2024  3:22 a. m.          26624 licmgr10.dll
-a----        1/4/2024  3:22 a. m.          25600 linkinfo.dll
-a----       28/2/2025  8:23 a. m.          87552 loadperf.dll
-a----      18/5/2025  10:57 a. m.         861992 locale.nls
-a----       14/3/2025  7:57 p. m.         480768 localsec.dll
-a----        8/7/2025  4:26 p. m.         333312 LocationApi.dll
-a----       28/2/2025  8:24 a. m.          37888 LocationFrameworkInternalPS.dll
-a----       28/2/2025  8:24 a. m.          27456 LocationFrameworkPS.dll
-a----      17/6/2025  10:26 a. m.         332800 LockAppBroker.dll
-a----      17/6/2025  10:26 a. m.         307712 LockScreenData.dll
-a----       28/2/2025  8:24 a. m.          67584 lodctr.exe
-a----       1/4/2024  12:30 p. m.          90112 logagent.exe
-a----       28/2/2025  8:24 a. m.          66560 loghours.dll
-a----        1/4/2024  3:22 a. m.          86016 logman.exe
-a----      17/6/2025  10:27 a. m.         208184 logoncli.dll
-a----       28/2/2025  8:24 a. m.           2560 lpk.dll
-a----      13/8/2025  10:55 a. m.          25088 lsmproxy.dll
-a----      13/8/2025  10:55 a. m.          71680 luiapi.dll
-a----        1/4/2024  3:22 a. m.         144998 lusrmgr.msc
-a----        1/4/2024  3:22 a. m.          40448 lxutil.dll
-a----        1/4/2024  3:22 a. m.           2560 lz32.dll
-a----        1/4/2024  3:22 a. m.           9926 l_intl.nls
-a----        1/4/2024  3:22 a. m.          44544 Magnification.dll
-a----      13/8/2025  10:55 a. m.         751104 Magnify.exe
-a----       28/2/2025  8:24 a. m.          60928 main.cpl
-a----        1/4/2024  3:22 a. m.          69632 makecab.exe
-a----       28/2/2025  8:24 a. m.         441344 MapConfiguration.dll
-a----       28/2/2025  8:24 a. m.         181248 MapControlCore.dll
-a----       28/2/2025  8:24 a. m.           2560 MapControlStringsRes.dll
-a----       28/2/2025  8:24 a. m.        1912320 MapGeocoder.dll
-a----        8/7/2025  4:26 p. m.         138752 mapi32.dll
-a----        8/7/2025  4:26 p. m.         138752 mapistub.dll
-a----      13/8/2025  10:55 a. m.        2424320 MapRouter.dll
-a----       28/2/2025  8:24 a. m.          99328 MapsBtSvc.dll
-a----       28/2/2025  8:24 a. m.         160688 mavinject.exe
-a----      13/8/2025  10:55 a. m.         508928 MbaeApi.dll
-a----        8/7/2025  4:26 p. m.         921600 MbaeApiPublic.dll
-a----      18/5/2025  10:58 a. m.         477696 mbsmsapi.dll
-a----        1/4/2024  3:22 a. m.          71168 mbussdapi.dll
-a----      18/5/2025  10:58 a. m.          96768 mcbuilder.exe
-a----      31/3/2024  12:45 p. m.         147456 MCCSEngineShared.dll
-a----       28/2/2025  8:24 a. m.          86016 mciavi32.dll
-a----        1/4/2024  3:22 a. m.          41984 mcicda.dll
-a----        1/4/2024  3:22 a. m.          41984 mciqtz32.dll
-a----        1/4/2024  3:22 a. m.          25088 mciseq.dll
-a----        1/4/2024  3:22 a. m.          25600 mciwave.dll
-a----       28/2/2025  8:24 a. m.         923648 MCRecvSrc.dll
-a----        1/4/2024  3:22 a. m.          62464 mdminst.dll
-a----       14/3/2025  7:57 p. m.          34304 mdmlocalmanagement.dll
-a----      13/8/2025  10:55 a. m.         446464 mdmregistration.dll
-a----      17/6/2025  10:26 a. m.         857088 MessagingDataModel2.dll
-a----       16/9/2025  5:21 p. m.             71 MeWMIProv.log
-a----      13/8/2025  10:55 a. m.         499464 mf.dll
-a----      18/5/2025  10:57 a. m.          80896 mf3216.dll
-a----      18/5/2025  10:58 a. m.        1437464 mfAACEnc.dll
-a----      13/8/2025  10:55 a. m.        1316080 mfasfsrcsnk.dll
-a----        8/7/2025  4:26 p. m.         905992 mfaudiocnv.dll
-a----       11/6/2025  5:25 a. m.        4853888 mfc140.dll
-a----       11/6/2025  5:25 a. m.          51360 mfc140chs.dll
-a----       11/6/2025  5:25 a. m.          51280 mfc140cht.dll
-a----      20/10/2024  3:58 p. m.        9073208 mfc140d.dll
-a----       11/6/2025  5:25 a. m.          79984 mfc140deu.dll
-a----       11/6/2025  5:25 a. m.          70280 mfc140enu.dll
-a----       11/6/2025  5:25 a. m.          78976 mfc140esn.dll
-a----       11/6/2025  5:25 a. m.          79976 mfc140fra.dll
-a----       11/6/2025  5:25 a. m.          77936 mfc140ita.dll
-a----       11/6/2025  5:25 a. m.          59008 mfc140jpn.dll
-a----       11/6/2025  5:25 a. m.          58496 mfc140kor.dll
-a----       11/6/2025  5:25 a. m.          75912 mfc140rus.dll
-a----       11/6/2025  5:25 a. m.        4880464 mfc140u.dll
-a----      20/10/2024  3:58 p. m.        9145912 mfc140ud.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40.dll
-a----        1/4/2024  3:22 a. m.         924944 mfc40u.dll
-a----      17/6/2025  10:26 a. m.        1265664 mfc42.dll
-a----      17/6/2025  10:26 a. m.        1185280 mfc42u.dll
-a----      13/8/2025  10:55 a. m.         678696 MFCaptureEngine.dll
-a----       11/6/2025  5:25 a. m.          87152 mfcm140.dll
-a----      20/10/2024  3:58 p. m.          99384 mfcm140d.dll
-a----       11/6/2025  5:25 a. m.          87120 mfcm140u.dll
-a----      20/10/2024  3:58 p. m.          98888 mfcm140ud.dll
-a----      13/8/2025  10:55 a. m.        3785512 mfcore.dll
-a----        1/4/2024  3:22 a. m.          29696 mfcsubs.dll
-a----      17/6/2025  10:26 a. m.         788288 mfds.dll
-a----      17/6/2025  10:26 a. m.         220672 MFDshowReverseBridge.dll
-a----       28/2/2025  8:24 a. m.         176640 mfdvdec.dll
-a----      18/5/2025  10:58 a. m.          70656 mferror.dll
-a----      18/5/2025  10:58 a. m.          46592 mfh263enc.dll
-a----        8/7/2025  4:26 p. m.         557568 mfh264enc.dll
-a----      13/8/2025  10:55 a. m.         209920 mfksproxy.dll
-a----      13/8/2025  10:55 a. m.        3811328 MFMediaEngine.dll
-a----      13/8/2025  10:55 a. m.         367616 mfmjpegdec.dll
-a----      13/8/2025  10:55 a. m.         884736 mfmkvsrcsnk.dll
-a----      17/6/2025  10:26 a. m.        1975168 mfmp4srcsnk.dll
-a----      13/8/2025  10:55 a. m.         999976 mfmpeg2srcsnk.dll
-a----       28/2/2025  8:24 a. m.         935456 mfnetcore.dll
-a----       28/2/2025  8:24 a. m.        1278288 mfnetsrc.dll
-a----       1/4/2024  12:30 p. m.        1087680 mfperfhelper.dll
-a----      13/8/2025  10:55 a. m.        1744808 mfplat.dll
-a----      13/8/2025  10:55 a. m.         523800 MFPlay.dll
-a----       28/2/2025  8:24 a. m.          44520 mfpmp.exe
-a----       28/2/2025  8:24 a. m.         113200 mfps.dll
-a----      13/8/2025  10:55 a. m.         769616 mfreadwrite.dll
-a----      13/8/2025  10:55 a. m.         549048 mfsensorgroup.dll
-a----      17/6/2025  10:26 a. m.        1451408 mfsrcsnk.dll
-a----      13/8/2025  10:55 a. m.        1369272 mfsvr.dll
-a----       1/4/2024  12:30 p. m.         352176 mftranscode.dll
-a----       1/4/2024  12:30 p. m.          87176 mfvdsp.dll
-a----       1/4/2024  12:30 p. m.          40960 mfvfw.dll
-a----       28/2/2025  8:24 a. m.         243712 MFWMAAEC.DLL
-a----        1/4/2024  6:55 p. m.       20707960 mfxplugin32_hw.dll
-a----        1/4/2024  3:22 a. m.          19456 mgmtapi.dll
-a----        1/4/2024  3:22 a. m.         103936 mi.dll
-a----        1/4/2024  3:22 a. m.          74240 mibincodec.dll
-a----      13/8/2025  10:54 a. m.         163840 Microsoft.Bluetooth.Proxy.dll
-a----      13/8/2025  10:55 a. m.         600064 Microsoft.Internal.FrameworkUdk.System.dll
-a----        1/4/2024  3:22 a. m.          74392 Microsoft.Internal.WarpPal.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Management.Infrastructure.Native.Unmanaged.dll
-a----      13/8/2025  10:55 a. m.        1513856 Microsoft.Uev.AppAgent.dll
-a----       28/2/2025  8:24 a. m.          51200 Microsoft.Uev.Office2010CustomActions.dll
-a----      13/8/2025  10:55 a. m.         399360 Microsoft.Uev.Office2013CustomActions.dll
-a----        1/4/2024  3:22 a. m.          15360 Microsoft.Windows.Storage.Core.dll
-a----        1/4/2024  3:22 a. m.          14848 Microsoft.Windows.Storage.StorageBusCache.dll
-a----        8/7/2025  4:27 p. m.         240640 MicrosoftAccountTokenProvider.dll
-a----      13/8/2025  10:55 a. m.         469504 MicrosoftAccountWAMExtension.dll
-a----       28/2/2025  8:23 a. m.          21504 midimap.dll
-a----        1/4/2024  3:22 a. m.         102832 migisol.dll
-a----       28/2/2025  8:24 a. m.         183296 miguiresource.dll
-a----        1/4/2024  3:22 a. m.          62464 mimefilt.dll
-a----        1/4/2024  3:22 a. m.         120832 mimofcodec.dll
-a----        1/4/2024  3:22 a. m.          18944 MinstoreEvents.dll
-a----      18/5/2025  10:58 a. m.         913920 MiracastReceiver.dll
-a----      18/5/2025  10:58 a. m.          76288 MiracastReceiverExt.dll
-a----        1/4/2024  3:22 a. m.          33792 MirrorDrvCompat.dll
-a----      13/8/2025  10:55 a. m.        2972064 mispace.dll
-a----        1/4/2024  3:22 a. m.          78336 MitigationConfiguration.dll
-a----       14/3/2025  7:58 p. m.         188416 miutils.dll
-a----        1/4/2024  3:22 a. m.         673088 mlang.dat
-a----        1/4/2024  3:22 a. m.         203264 mlang.dll
-a----      13/8/2025  10:55 a. m.        1542656 mmc.exe
-a----        1/4/2024  3:24 a. m.           3103 mmc.exe.config
-a----        8/7/2025  4:26 p. m.         154624 mmcbase.dll
-a----      13/8/2025  10:55 a. m.        1789440 mmcndmgr.dll
-a----        8/7/2025  4:26 p. m.         120832 mmcshext.dll
-a----      13/8/2025  10:55 a. m.         527920 MMDevAPI.dll
-a----       28/2/2025  8:24 a. m.        1390080 mmgaclient.dll
-a----        1/4/2024  3:22 a. m.          52736 mmgaproxystub.dll
-a----       28/2/2025  8:24 a. m.        1065984 mmgaserver.exe
-a----        1/4/2024  3:22 a. m.           3584 mmres.dll
-a----      18/5/2025  10:58 a. m.         301568 mmsys.cpl
-a----      18/5/2025  10:57 a. m.          82944 mobilenetworking.dll
-a----        1/4/2024  3:22 a. m.          97280 mobsync.exe
-a----        1/4/2024  3:22 a. m.          27648 mode.com
-a----       28/2/2025  8:24 a. m.         171520 modemui.dll
-a----        1/4/2024  3:22 a. m.          25088 more.com
-a----        1/4/2024  3:22 a. m.           2560 moricons.dll
-a----       28/2/2025  8:24 a. m.          88576 MosHostClient.dll
-a----      17/6/2025  10:26 a. m.          91136 MosStorage.dll
-a----        1/4/2024  3:22 a. m.          15872 mountvol.exe
-a----      17/6/2025  10:26 a. m.          96648 MP3DMOD.DLL
-a----       1/4/2024  12:30 p. m.         272128 MP43DECD.DLL
-a----        8/7/2025  4:26 p. m.         352288 MP4SDECD.DLL
-a----      17/6/2025  10:27 a. m.          80816 Mpeg2Data.ax
-a----       28/2/2025  8:24 a. m.          79304 MpeHttpExt.dll
-a----       28/2/2025  8:24 a. m.         229808 mpg2splt.ax
-a----       28/2/2025  8:24 a. m.         273288 MPG4DECD.DLL
-a----       28/2/2025  8:24 a. m.          95136 mpr.dll
-a----      13/8/2025  10:55 a. m.         458752 mprapi.dll
-a----        8/7/2025  4:26 p. m.         748544 mprddm.dll
-a----        8/7/2025  4:26 p. m.         411648 mprdim.dll
-a----        1/4/2024  3:22 a. m.          13312 mprext.dll
-a----       28/2/2025  8:24 a. m.         115712 mprmsg.dll
-a----       28/2/2025  8:24 a. m.          14848 MRINFO.EXE
-a----      13/8/2025  10:55 a. m.         921504 MrmCoreR.dll
-a----      13/8/2025  10:55 a. m.         330112 MrmDeploy.dll
-a----      13/8/2025  10:55 a. m.         651776 MrmIndexer.dll
-a----        1/4/2024  3:22 a. m.          15360 mrt100.dll
-a----        1/4/2024  3:22 a. m.          16896 mrt_map.dll
-a----        1/4/2024  3:22 a. m.          50688 ms3dthumbnailprovider.dll
-a----      18/5/2025  10:58 a. m.         121344 msaatext.dll
-a----      17/6/2025  10:26 a. m.         204800 MSAC3ENC.DLL
-a----       28/2/2025  8:23 a. m.          97704 msacm32.dll
-a----       28/2/2025  8:24 a. m.          28160 msacm32.drv
-a----        1/4/2024  3:22 a. m.          34048 msadp32.acm
-a----        1/4/2024  3:22 a. m.           2560 msafd.dll
-a----       1/4/2024  12:30 p. m.          51200 MSAlacDecoder.dll
-a----       1/4/2024  12:30 p. m.          57344 MSAlacEncoder.dll
-a----       1/4/2024  12:30 p. m.         136704 MSAMRNBDecoder.dll
-a----       1/4/2024  12:30 p. m.         215040 MSAMRNBEncoder.dll
-a----       1/4/2024  12:30 p. m.          26112 MSAMRNBSink.dll
-a----       1/4/2024  12:30 p. m.          99840 MSAMRNBSource.dll
-a----      13/8/2025  10:55 a. m.          52256 msasn1.dll
-a----      13/8/2025  10:55 a. m.         866192 MSAudDecMFT.dll
-a----        8/7/2025  4:26 p. m.         155648 msaudite.dll
-a----        1/4/2024  3:22 a. m.          34816 msauserext.dll
-a----      18/5/2025  10:58 a. m.         273920 mscandui.dll
-a----        1/4/2024  3:22 a. m.          12288 mscat32.dll
-a----       28/2/2025  8:25 a. m.         235520 msclmd.dll
-a----      13/8/2025  10:55 a. m.         680824 mscms.dll
-a----      18/5/2025  10:58 a. m.         327168 mscoree.dll
-a----        1/4/2024  3:22 a. m.          19968 mscorier.dll
-a----        1/4/2024  3:22 a. m.          83848 mscories.dll
-a----        1/4/2024  3:22 a. m.           2560 mscpx32r.dLL
-a----        1/4/2024  3:22 a. m.          14848 mscpxl32.dLL
-a----      13/8/2025  10:55 a. m.        1159040 msctf.dll
-a----        1/4/2024  3:22 a. m.           9216 msctfime.ime
-a----      18/5/2025  10:58 a. m.          71168 MsCtfMonitor.dll
-a----      18/5/2025  10:58 a. m.          70144 msctfp.dll
-a----      18/5/2025  10:58 a. m.         118784 msctfui.dll
-a----      18/5/2025  10:58 a. m.         689152 msctfuimanager.dll
-a----        1/4/2024  3:22 a. m.         152064 msdadiag.dll
-a----       28/2/2025  8:23 a. m.         137728 msdart.dll
-a----        1/4/2024  3:22 a. m.           5120 msdatsrc.tlb
-a----       28/2/2025  8:24 a. m.         459056 msdelta.dll
-a----        1/4/2024  3:22 a. m.          33000 msdmo.dll
-a----        1/4/2024  3:22 a. m.         450048 msdrm.dll
-a----       28/2/2025  8:24 a. m.         440320 msdt.exe
-a----      13/8/2025  10:55 a. m.         811008 msdtcprx.dll
-a----      13/8/2025  10:55 a. m.          13312 msdtcspoffln.dll
-a----      13/8/2025  10:55 a. m.         335872 msdtcuiu.dll
-a----        1/4/2024  3:22 a. m.          22528 msdtcVSp1res.dll
-a----      17/6/2025  10:27 a. m.          79800 MSDvbNP.ax
-a----      17/6/2025  10:26 a. m.           5632 msdxm.ocx
-a----       31/3/2024  3:29 p. m.          44032 msdxm.tlb
-a----        1/4/2024  3:22 a. m.         409600 msexch40.dll
-a----        1/4/2024  3:22 a. m.         343040 msexcl40.dll
-a----       28/2/2025  8:24 a. m.         683008 msfeeds.dll
-a----       28/2/2025  8:24 a. m.          68096 msfeedsbs.dll
-a----        1/4/2024  3:22 a. m.          13824 msfeedssync.exe
-a----       28/2/2025  8:24 a. m.         391168 MSFlacDecoder.dll
-a----       28/2/2025  8:24 a. m.         282624 MSFlacEncoder.dll
-a----      13/8/2025  10:55 a. m.        2883072 msftedit.dll
-a----        1/4/2024  3:22 a. m.          26400 msg711.acm
-a----       28/2/2025  8:24 a. m.          39376 msgsm32.acm
-a----       28/2/2025  8:24 a. m.          13312 mshta.exe
-a----      13/8/2025  10:55 a. m.       18721280 mshtml.dll
-a----       14/3/2025  7:58 p. m.        2755584 mshtml.tlb
-a----        1/4/2024  3:22 a. m.          64000 MshtmlDac.dll
-a----       28/2/2025  8:24 a. m.          80896 mshtmled.dll
-a----      17/6/2025  10:26 a. m.          49152 mshtmler.dll
-a----      13/8/2025  10:55 a. m.        2882448 msi.dll
-a----        1/4/2024  3:22 a. m.          15872 msidcrl40.dll
-a----       28/2/2025  8:23 a. m.          52736 msident.dll
-a----        1/4/2024  3:22 a. m.           9728 msidle.dll
-a----        1/4/2024  3:22 a. m.           5120 msidntld.dll
-a----      17/6/2025  10:26 a. m.         278016 msieftp.dll
-a----       28/2/2025  8:24 a. m.         145920 msiexec.exe
-a----      13/8/2025  10:55 a. m.         473088 msihnd.dll
-a----      18/5/2025  10:57 a. m.          17920 msiltcfg.dll
-a----       28/2/2025  8:24 a. m.           7168 msimg32.dll
-a----      13/8/2025  10:55 a. m.          26112 msimsg.dll
-a----        1/4/2024  3:22 a. m.          38400 msimtf.dll
-a----      13/8/2025  10:55 a. m.         348672 msinfo32.exe
-a----      18/5/2025  10:57 a. m.          55296 msisip.dll
-a----      13/8/2025  10:55 a. m.         205312 msIso.dll
-a----        1/4/2024  3:22 a. m.          10240 msiwer.dll
-a----        1/4/2024  3:22 a. m.        1318912 msjet40.dll
-a----        1/4/2024  3:22 a. m.         518144 msjetoledb40.dll
-a----        1/4/2024  3:22 a. m.           8704 msjint40.dll
-a----        1/4/2024  3:22 a. m.          83968 msjter40.dll
-a----        1/4/2024  3:22 a. m.         290816 msjtes40.dll
-a----      18/5/2025  10:58 a. m.         172032 mskeyprotcli.dll
-a----       28/2/2025  8:24 a. m.          52736 mskeyprotect.dll
-a----        1/4/2024  3:22 a. m.         164352 msls31.dll
-a----        1/4/2024  3:22 a. m.         241664 msltus40.dll
-a----        8/7/2025  4:26 p. m.         883272 msmpeg2ac3dec.dll
-a----      13/8/2025  10:55 a. m.         586752 msmpeg2adec.dll
-a----        8/7/2025  4:26 p. m.         780288 MSMPEG2ENC.DLL
-a----      13/8/2025  10:55 a. m.        2702360 msmpeg2vdec.dll
-a----      17/6/2025  10:27 a. m.         223176 MSNP.ax
-a----        8/7/2025  4:26 p. m.          64000 msobjs.dll
-a----      24/7/2019  10:43 a. m.          79736 msodbcdiag17.dll
-a----      24/7/2019  10:44 a. m.        1665400 msodbcsql17.dll
-a----       28/2/2025  8:24 a. m.          98816 msoert2.dll
-a----       28/6/2022  8:52 p. m.        2308096 msoledbsql.dll
-a----       1/4/2024  12:30 p. m.         150016 MSOpusDecoder.dll
-a----        1/4/2024  3:22 a. m.           2560 msorc32r.dll
-a----        1/4/2024  3:22 a. m.         162816 msorcl32.dll
-a----       28/2/2025  8:24 a. m.          48432 mspatcha.dll
-a----       28/2/2025  8:24 a. m.          67584 mspatchc.dll
-a----        1/4/2024  3:22 a. m.         377344 mspbde40.dll
-a----      13/8/2025  10:55 a. m.        1498624 MSPhotography.dll
-a----       28/2/2025  8:24 a. m.          48128 msports.dll
-a----      17/6/2025  10:26 a. m.          77312 msra.exe
-a----       28/2/2025  8:24 a. m.           7680 MsraLegacy.tlb
-a----       28/2/2025  8:24 a. m.          10752 msrating.dll
-a----        1/4/2024  3:22 a. m.         314368 msrd2x40.dll
-a----        1/4/2024  3:22 a. m.         354304 msrd3x40.dll
-a----        1/4/2024  3:22 a. m.         152064 msrdc.dll
-a----        1/4/2024  3:22 a. m.          52224 MsRdpWebAccess.dll
-a----        1/4/2024  3:22 a. m.         616960 msrepl40.dll
-a----       28/2/2025  8:24 a. m.          17408 msrle32.dll
-a----      13/8/2025  10:55 a. m.         119808 msscntrs.dll
-a----        1/4/2024  3:22 a. m.         103936 msscript.ocx
-a----      18/5/2025  10:58 a. m.          83968 mssign32.dll
-a----        1/4/2024  3:22 a. m.           9728 mssip32.dll
-a----      13/8/2025  10:55 a. m.          98816 mssitlb.dll
-a----      13/8/2025  10:55 a. m.        1081344 MsSpellCheckingFacility.dll
-a----      13/8/2025  10:55 a. m.         202752 mssph.dll
-a----      13/8/2025  10:55 a. m.          59904 mssprxy.dll
-a----      13/8/2025  10:55 a. m.        2579456 mssrch.dll
-a----      13/8/2025  10:55 a. m.         306176 mssvp.dll
-a----        1/4/2024  3:22 a. m.         117248 mstask.dll
-a----        1/4/2024  3:22 a. m.         273920 mstext40.dll
-a----      13/8/2025  10:55 a. m.        1214464 mstsc.exe
-a----      13/8/2025  10:55 a. m.        8334848 mstscax.dll
-a----      18/5/2025  10:58 a. m.         228352 msutb.dll
-a----      13/8/2025  10:55 a. m.         519040 msv1_0.dll
-a----        1/4/2024  3:22 a. m.        1436032 msvbvm60.dll
-a----       14/3/2025  7:58 p. m.          66048 msvcirt.dll
-a----       18/3/2010  8:15 a. m.         421200 msvcp100.dll
-a----       26/7/2012  6:08 p. m.         534480 msvcp110.dll
-a----        1/4/2024  3:22 a. m.         425552 msvcp110_win.dll
-a----       5/10/2013  1:38 a. m.         455328 msvcp120.dll
-a----        1/4/2024  3:22 a. m.         485576 msvcp120_clr0400.dll
-a----       11/6/2025  5:25 a. m.         447616 msvcp140.dll
-a----      20/10/2024  3:58 p. m.         721976 msvcp140d.dll
-a----      20/10/2024  3:58 p. m.          90168 msvcp140d_atomic_wait.dll
-a----      20/10/2024  3:58 p. m.          22088 msvcp140d_codecvt_ids.dll
-a----       11/6/2025  5:25 a. m.          33896 msvcp140_1.dll
-a----      20/10/2024  3:58 p. m.          25656 msvcp140_1d.dll
-a----       11/6/2025  5:25 a. m.         294992 msvcp140_2.dll
-a----      20/10/2024  3:58 p. m.         295992 msvcp140_2d.dll
-a----       11/6/2025  5:25 a. m.          47240 msvcp140_atomic_wait.dll
-a----        1/4/2024  3:22 a. m.         439200 msvcp140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          30824 msvcp140_codecvt_ids.dll
-a----        1/4/2024  3:22 a. m.         467456 msvcp60.dll
-a----      13/8/2025  10:55 a. m.         505736 msvcp_win.dll
-a----       18/3/2010  8:15 a. m.         770384 msvcr100.dll
-a----        1/4/2024  3:22 a. m.          12704 msvcr100_clr0400.dll
-a----       26/7/2012  6:08 p. m.         862664 msvcr110.dll
-a----       5/10/2013  1:38 a. m.         970912 msvcr120.dll
-a----        1/4/2024  3:22 a. m.         987840 msvcr120_clr0400.dll
-a----      13/8/2025  10:55 a. m.         809408 msvcrt.dll
-a----        1/4/2024  3:22 a. m.         253952 msvcrt20.dll
-a----        1/4/2024  3:22 a. m.          60928 msvcrt40.dll
-a----        1/4/2024  3:22 a. m.         128512 msvfw32.dll
-a----       28/2/2025  8:24 a. m.          37888 msvidc32.dll
-a----      18/5/2025  10:58 a. m.        2192384 MSVidCtl.dll
-a----       28/2/2025  8:24 a. m.         585208 MSVideoDSP.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVP9DEC.dll
-a----      13/8/2025  10:55 a. m.        1153344 msvproc.dll
-a----      17/6/2025  10:26 a. m.          37776 MSVPXENC.dll
-a----       14/3/2025  7:58 p. m.         209240 MSWB7.dll
-a----        1/4/2024  3:22 a. m.         866816 mswdat10.dll
-a----       1/4/2024  12:30 p. m.         346112 mswmdm.dll
-a----      13/8/2025  10:55 a. m.         327584 mswsock.dll
-a----        1/4/2024  3:22 a. m.         640512 mswstr10.dll
-a----        1/4/2024  3:22 a. m.         476672 msxbde40.dll
-a----      18/5/2025  10:58 a. m.        1371648 msxml3.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml3r.dll
-a----      18/5/2025  10:58 a. m.        1820784 msxml6.dll
-a----       28/2/2025  8:24 a. m.           2560 msxml6r.dll
-a----        1/4/2024  3:22 a. m.          26624 msyuv.dll
-a----      13/8/2025  10:55 a. m.         223648 MTF.dll
-a----       28/2/2025  8:24 a. m.         125440 mtstocom.exe
-a----      13/8/2025  10:55 a. m.         440832 mtxclu.dll
-a----        1/4/2024  3:22 a. m.          26112 mtxdm.dll
-a----        1/4/2024  3:22 a. m.           8704 mtxex.dll
-a----        1/4/2024  3:22 a. m.          30720 mtxlegih.dll
-a----      17/6/2025  10:26 a. m.         147456 mtxoci.dll
-a----       28/2/2025  8:24 a. m.          15872 muifontsetup.dll
-a----      18/5/2025  10:57 a. m.          72704 MuiUnattend.exe
-a----       28/2/2025  8:24 a. m.          91648 mycomput.dll
-a----        1/4/2024  3:22 a. m.          44032 mydocs.dll
-a----      13/8/2025  10:55 a. m.          55192 NAPCRYPT.DLL
-a----        1/4/2024  3:22 a. m.          69272 NapiNSP.dll
-a----      18/5/2025  10:58 a. m.         839680 NaturalLanguage6.dll
-a----       1/4/2024  12:30 p. m.          20480 NcaApi.dll
-a----        1/4/2024  3:22 a. m.          21504 NcdProp.dll
-a----        1/4/2024  3:22 a. m.          39936 nci.dll
-a----      17/6/2025  10:27 a. m.          60928 ncobjapi.dll
-a----        1/4/2024  3:22 a. m.         100864 ncpa.cpl
-a----      13/8/2025  10:55 a. m.         154016 ncrypt.dll
-a----      13/8/2025  10:55 a. m.         434688 ncryptprov.dll
-a----       28/2/2025  8:24 a. m.         124016 ncryptsslp.dll
-a----       28/2/2025  8:24 a. m.          66048 ndadmin.exe
-a----        1/4/2024  3:22 a. m.          10752 nddeapi.dll
-a----      13/8/2025  10:55 a. m.         301568 ndfapi.dll
-a----        1/4/2024  3:22 a. m.          36864 ndfetw.dll
-a----        1/4/2024  3:22 a. m.            565 NdfEventView.xml
-a----        1/4/2024  3:22 a. m.          86016 ndfhcdiscovery.dll
-a----        1/4/2024  3:22 a. m.          20992 ndproxystub.dll
-a----        8/7/2025  4:26 p. m.         128512 negoexts.dll
-a----      17/6/2025  10:26 a. m.          50688 net.exe
-a----        1/4/2024  3:22 a. m.         143872 net1.exe
-a----        1/4/2024  3:22 a. m.          75928 netapi32.dll
-a----        1/4/2024  3:22 a. m.          16384 netbios.dll
-a----        1/4/2024  3:22 a. m.          23552 netbtugc.exe
-a----       28/2/2025  8:24 a. m.         181760 netcenter.dll
-a----        1/4/2024  3:22 a. m.          67072 NetCfgNotifyObjectHost.exe
-a----        1/4/2024  3:22 a. m.          88480 netcfgx.dll
-a----        1/4/2024  3:22 a. m.         255488 netdiagfx.dll
-a----       28/2/2025  8:24 a. m.          88064 NetDriverInstall.dll
-a----      17/6/2025  10:26 a. m.          20480 netevent.dll
-a----      18/5/2025  10:58 a. m.          94720 netfxperf.dll
-a----      17/6/2025  10:26 a. m.           2560 neth.dll
-a----        8/7/2025  4:26 p. m.         137728 netid.dll
-a----      13/8/2025  10:55 a. m.         179712 netiohlp.dll
-a----       28/2/2025  8:24 a. m.          29184 netiougc.exe
-a----       28/2/2025  8:23 a. m.         158720 netjoin.dll
-a----      13/8/2025  10:55 a. m.         862208 netlogon.dll
-a----      17/6/2025  10:26 a. m.           2560 netmsg.dll
-a----      17/6/2025  10:26 a. m.         207872 netplwiz.dll
-a----       28/2/2025  8:23 a. m.          38400 Netplwiz.exe
-a----        8/7/2025  4:26 p. m.         354816 netprofm.dll
-a----        1/4/2024  3:22 a. m.          55296 netprovfw.dll
-a----        1/4/2024  3:22 a. m.          57856 netprovisionsp.dll
-a----      13/8/2025  10:55 a. m.         171392 NetSetupApi.dll
-a----      13/8/2025  10:55 a. m.         650624 NetSetupEngine.dll
-a----      17/6/2025  10:26 a. m.         405504 NetSetupShim.dll
-a----      13/8/2025  10:55 a. m.          87040 netsh.exe
-a----      18/5/2025  10:58 a. m.         463872 netshell.dll
-a----      13/8/2025  10:55 a. m.          38912 NETSTAT.EXE
-a----      13/8/2025  10:55 a. m.         464384 nettrace.dll
-a----      13/8/2025  10:55 a. m.         137960 nettracehelper.dll
-a----       28/2/2025  8:24 a. m.          39328 netutils.dll
-a----      18/5/2025  10:57 a. m.         113152 NetworkCollectionAgent.dll
-a----        1/4/2024  3:22 a. m.          70144 networkexplorer.dll
-a----      31/3/2024  12:46 p. m.         107520 networkhelper.dll
-a----        1/4/2024  3:22 a. m.          52736 networkitemfactory.dll
-a----      13/8/2025  10:55 a. m.         267264 newdev.dll
-a----       28/2/2025  8:24 a. m.          68096 newdev.exe
-a----      13/8/2025  10:55 a. m.         614912 ngccredprov.dll
-a----      18/5/2025  10:58 a. m.         176640 ngckeyenum.dll
-a----      13/8/2025  10:55 a. m.         155136 ngcksp.dll
-a----        1/4/2024  3:22 a. m.          64512 ngclocal.dll
-a----      13/8/2025  10:55 a. m.         397312 ngcutils.dll
-a----      13/8/2025  10:55 a. m.         382464 ninput.dll
-a----      13/8/2025  10:55 a. m.          24064 nlaapi.dll
-a----      13/8/2025  10:55 a. m.         127488 nlansp_c.dll
-a----      13/8/2025  10:55 a. m.         199064 nlhtml.dll
-a----       28/2/2025  8:23 a. m.         158208 nlmgp.dll
-a----      13/8/2025  10:55 a. m.          19456 nlmproxy.dll
-a----      13/8/2025  10:55 a. m.          17920 nlmsprep.dll
-a----        8/7/2025  4:26 p. m.          94592 nlsbres.dll
-a----        1/4/2024  3:22 a. m.        1541120 NlsData0000.dll
-a----      18/5/2025  10:58 a. m.        9604096 NlsData000a.dll
-a----       28/2/2025  8:24 a. m.          10752 Nlsdl.dll
-a----      18/5/2025  10:58 a. m.         185344 NmaDirect.dll
-a----        1/4/2024  3:24 a. m.            741 NOISE.DAT
-a----      18/5/2025  10:58 a. m.          79872 noise.dll
-a----        1/4/2024  3:22 a. m.           5120 normaliz.dll
-a----      18/5/2025  10:58 a. m.         307200 notepad.exe
-a----        1/4/2024  3:22 a. m.          48640 npmproxy.dll
-a----        8/7/2025  4:26 p. m.         173056 NPSM.dll
-a----      18/5/2025  10:58 a. m.         132096 NPSMDesktopProvider.dll
-a----       28/2/2025  8:24 a. m.           8192 nrtapi.dll
-a----      13/8/2025  10:55 a. m.          83208 nshdnsclient.dll
-a----      13/8/2025  10:55 a. m.          86816 nshhttp.dll
-a----        1/4/2024  3:22 a. m.         335360 nshipsec.dll
-a----      13/8/2025  10:55 a. m.         673792 nshwfp.dll
-a----      13/8/2025  10:55 a. m.          21752 nsi.dll
-a----      13/8/2025  10:55 a. m.          79360 nslookup.exe
-a----       28/2/2025  8:24 a. m.         164272 ntasn1.dll
-a----      13/8/2025  10:55 a. m.        1812520 ntdll.dll
-a----        1/4/2024  3:22 a. m.          99328 ntdsapi.dll
-a----       28/2/2025  8:24 a. m.          67584 ntlanman.dll
-a----        1/4/2024  3:22 a. m.          17920 ntlanui2.dll
-a----      13/8/2025  10:55 a. m.          59992 NtlmShared.dll
-a----      17/6/2025  10:27 a. m.         156104 ntmarta.dll
-a----      13/8/2025  10:55 a. m.         391168 ntprint.dll
-a----       28/2/2025  8:24 a. m.          62464 ntprint.exe
-a----      13/8/2025  10:55 a. m.         533504 ntshrui.dll
-a----      17/6/2025  10:27 a. m.          16896 ntvdm64.dll
-a----        1/4/2024  3:22 a. m.         571904 objsel.dll
-a----       28/2/2025  8:24 a. m.         131584 occache.dll
-a----      13/8/2025  10:55 a. m.         200704 ocsetapi.dll
-a----      18/5/2025  10:58 a. m.         659456 odbc32.dll
-a----      18/5/2025  10:58 a. m.          72704 odbcad32.exe
-a----        1/4/2024  3:22 a. m.          41472 odbcbcp.dll
-a----       28/2/2025  8:24 a. m.          24576 odbcconf.dll
-a----        1/4/2024  3:22 a. m.          22016 odbcconf.exe
-a----        1/4/2024  3:22 a. m.           4453 odbcconf.rsp
-a----        1/4/2024  3:22 a. m.         111104 odbccp32.dll
-a----        1/4/2024  3:22 a. m.          72192 odbccr32.dll
-a----        1/4/2024  3:22 a. m.          73216 odbccu32.dll
-a----       28/2/2025  8:24 a. m.         225280 odbcint.dll
-a----        1/4/2024  3:22 a. m.          10752 odbcji32.dll
-a----        1/4/2024  3:22 a. m.         325120 odbcjt32.dll
-a----        1/4/2024  3:22 a. m.         129024 odbctrac.dll
-a----        1/4/2024  3:22 a. m.           9216 oddbse32.dll
-a----        1/4/2024  3:22 a. m.           9216 odexl32.dll
-a----        1/4/2024  3:22 a. m.           9216 odfox32.dll
-a----        1/4/2024  3:22 a. m.           9216 odpdx32.dll
-a----        1/4/2024  3:22 a. m.           9216 odtext32.dll
-a----      17/6/2025  10:26 a. m.          99248 oemlicense.dll
-a----      13/8/2025  10:55 a. m.         312224 offfilt.dll
-a----      17/6/2025  10:26 a. m.          94128 offlinelsa.dll
-a----       28/2/2025  8:24 a. m.         251296 offlinesam.dll
-a----       14/3/2025  7:58 p. m.          67072 offreg.dll
-a----        1/4/2024  3:22 a. m.          38400 oflc-nz.rs
-a----        1/4/2024  3:22 a. m.           8960 ole2.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2disp.dll
-a----        1/4/2024  3:22 a. m.           8960 ole2nls.dll
-a----      13/8/2025  10:55 a. m.        1417808 ole32.dll
-a----      13/8/2025  10:55 a. m.         379904 oleacc.dll
-a----       14/3/2025  7:58 p. m.          10752 oleacchooks.dll
-a----      17/6/2025  10:26 a. m.           4608 oleaccrc.dll
-a----      13/8/2025  10:55 a. m.         665320 oleaut32.dll
-a----      17/6/2025  10:26 a. m.         117760 olecli32.dll
-a----       28/2/2025  8:24 a. m.         169984 oledlg.dll
-a----      18/5/2025  10:58 a. m.         137728 oleprn.dll
-a----      13/8/2025  10:55 a. m.         152576 olepro32.dll
-a----      18/5/2025  10:57 a. m.          66560 olesvr32.dll
-a----       28/2/2025  8:24 a. m.          89600 olethk32.dll
-a----      18/5/2025  10:57 a. m.         187040 omadmapi.dll
-a----        1/4/2024  3:22 a. m.          33792 OnDemandBrokerClient.dll
-a----       28/2/2025  8:24 a. m.          60928 OnDemandConnRouteHelper.dll
-a----      13/8/2025  10:55 a. m.         306864 OneCoreCommonProxyStub.dll
-a----      13/8/2025  10:55 a. m.        2668792 OneCoreUAPCommonProxyStub.dll
-a----      18/5/2025  10:58 a. m.         143360 OneSettingsClient.dll
-a----      13/8/2025  10:55 a. m.         208896 onex.dll
-a----        1/4/2024  3:22 a. m.          99840 onexui.dll
-a----       28/2/2025  8:24 a. m.        8300816 onnxruntime.dll
-a----      18/5/2025  10:57 a. m.        1543680 OpcServices.dll
-a----        1/4/2024  3:24 a. m.          66560 opencl.dll
-a----      17/6/2025  10:26 a. m.          62464 openfiles.exe
-a----      13/8/2025  10:55 a. m.         835072 opengl32.dll
-a----      18/5/2025  10:58 a. m.         131760 OpenWith.exe
-a----        1/4/2024  3:22 a. m.          44032 OposHost.exe
-a----        1/4/2024  3:22 a. m.         732000 ortcengine.dll
-a----        1/4/2024  3:22 a. m.          22016 osbaseln.dll
-a----        1/4/2024  3:22 a. m.           8192 osuninst.dll
-a----      13/8/2025  10:55 a. m.         103296 p9np.dll
-a----        1/4/2024  3:22 a. m.          36352 PackagedCWALauncher.exe
-a----        1/4/2024  3:22 a. m.          85504 packager.dll
-a----        1/4/2024  3:22 a. m.          12800 panmap.dll
-a----      18/5/2025  10:58 a. m.          59424 PasswordOnWakeSettingFlyout.exe
-a----      13/8/2025  10:55 a. m.          20480 PATHPING.EXE
-a----        1/4/2024  3:22 a. m.          54784 pautoenr.dll
-a----        1/4/2024  3:22 a. m.         709632 PayloadRestrictions.dll
-a----        1/4/2024  3:22 a. m.          13824 PaymentMediatorServiceProxy.dll
-a----      13/8/2025  10:55 a. m.          61952 pcacli.dll
-a----      13/8/2025  10:55 a. m.         311808 pcaui.dll
-a----      13/8/2025  10:55 a. m.         224768 pcaui.exe
-a----        1/4/2024  3:22 a. m.          13824 pcbp.rs
-a----        1/4/2024  3:22 a. m.            150 pcl.sep
-a----      13/8/2025  10:55 a. m.         922504 PCPKsp.dll
-a----      13/8/2025  10:55 a. m.         249344 pcrpf.dll
-a----      13/8/2025  10:55 a. m.          47104 PCShellCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.          23624 pcwum.dll
-a----       14/3/2025  7:58 p. m.         235008 pdh.dll
-a----      17/6/2025  10:26 a. m.         104448 pdhui.dll
-a----       28/2/2025  8:24 a. m.         194560 PeerDist.dll
-a----        8/7/2025  4:26 p. m.         440320 PeerDistSh.dll
-a----        1/4/2024  3:22 a. m.          19456 pegi-pt.rs
-a----        1/4/2024  3:22 a. m.          19456 pegi.rs
-a----       14/3/2025  7:58 p. m.          75776 PeopleAPIs.dll
-a----        1/4/2024  3:22 a. m.          12288 PerceptionSimulation.ProxyStubs.dll
-a----       8/10/2022  7:40 a. m.          75696 perf-MSSQL16.MSSQLSERVER-sqlagtctr.dll
-a----       8/10/2022  7:40 a. m.         128944 perf-MSSQLSERVER-sqlctr16.0.1000.6.dll
-a----        1/4/2024  3:22 a. m.          40960 perfdisk.dll
-a----      17/6/2025  10:26 a. m.          22016 perfhost.exe
-a----       28/2/2025  8:24 a. m.         150016 perfmon.exe
-a----        1/4/2024  3:22 a. m.         145519 perfmon.msc
-a----        1/4/2024  3:22 a. m.          46080 perfnet.dll
-a----        1/4/2024  3:22 a. m.          39424 perfos.dll
-a----        1/4/2024  3:22 a. m.          40448 perfproc.dll
-a----       28/2/2025  8:24 a. m.          52736 perfts.dll
-a----       12/3/2025  3:26 a. m.         271872 perf_gputiming.dll
-a----      17/6/2025  10:27 a. m.          46584 pfclient.dll
-a----        1/4/2024  3:22 a. m.         169472 PhoneCallHistoryApis.dll
-a----      13/8/2025  10:55 a. m.         492032 PhoneOm.dll
-a----       14/3/2025  7:58 p. m.          63488 PhonePlatformAbstraction.dll
-a----        8/7/2025  4:26 p. m.         312832 Phoneutil.dll
-a----        1/4/2024  3:22 a. m.           2560 PhoneutilRes.dll
-a----      17/6/2025  10:26 a. m.         523776 PhotoMetadataHandler.dll
-a----      18/5/2025  10:58 a. m.         518656 PhotoScreensaver.scr
-a----       14/3/2025  7:58 p. m.         288768 photowiz.dll
-a----      18/5/2025  10:58 a. m.         111664 PickerHost.exe
-a----      18/5/2025  10:57 a. m.         285184 PickerPlatform.dll
-a----       28/2/2025  8:24 a. m.          40448 pid.dll
-a----      17/6/2025  10:27 a. m.         884152 pidgenx.dll
-a----        1/4/2024  3:22 a. m.          35840 pifmgr.dll
-a----        1/4/2024  3:22 a. m.          52224 PimIndexMaintenanceClient.dll
-a----       28/2/2025  8:24 a. m.         801792 Pimstore.dll
-a----        1/4/2024  3:22 a. m.          19456 PING.EXE
-a----      13/8/2025  10:55 a. m.         249344 PkgMgr.exe
-a----      18/5/2025  10:58 a. m.         249344 pku2u.dll
-a----        8/7/2025  4:26 p. m.        1612800 pla.dll
-a----        1/4/2024  3:22 a. m.          68608 playlistfolder.dll
-a----      18/5/2025  10:58 a. m.         113664 PlaySndSrv.dll
-a----       28/2/2025  8:24 a. m.         265216 PlayToDevice.dll
-a----      18/5/2025  10:58 a. m.         356352 PlayToManager.dll
-a----        1/4/2024  3:22 a. m.         141312 playtomenu.dll
-a----       28/2/2025  8:24 a. m.         235008 PlayToReceiver.dll
-a----        1/4/2024  3:22 a. m.          34304 PlayToStatusProvider.dll
-a----       28/2/2025  8:24 a. m.          60928 pngfilt.dll
-a----      13/8/2025  10:55 a. m.         648728 policymanager.dll
-a----        1/4/2024  3:22 a. m.         281600 polstore.dll
-a----       28/2/2025  8:23 a. m.          76288 popkeycli.dll
-a----       1/8/2025  11:34 p. m.         508928 poqexec.exe
-a----       1/4/2024  12:30 p. m.         516608 PortableDeviceApi.dll
-a----       1/4/2024  12:30 p. m.         113664 PortableDeviceClassExtension.dll
-a----       1/4/2024  12:30 p. m.          60928 PortableDeviceConnectApi.dll
-a----       1/4/2024  12:30 p. m.          64000 PortableDeviceStatus.dll
-a----        1/4/2024  3:22 a. m.         135168 PortableDeviceSyncProvider.dll
-a----       1/4/2024  12:30 p. m.         148992 PortableDeviceTypes.dll
-a----      13/8/2025  10:55 a. m.         184832 PortableDeviceWiaCompat.dll
-a----       28/2/2025  8:24 a. m.          55296 POSyncServices.dll
-a----        1/4/2024  3:22 a. m.          36864 pots.dll
-a----      18/5/2025  10:58 a. m.         236544 powercfg.cpl
-a----      13/8/2025  10:55 a. m.         168448 powercfg.exe
-a----      18/5/2025  10:58 a. m.         144384 powercpl.dll
-a----      18/5/2025  10:58 a. m.         342544 powrprof.dll
-a----      18/5/2025  10:58 a. m.         243712 PresentationHost.exe
-a----        1/4/2024  3:22 a. m.          61440 PresentationHostProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 prevhost.exe
-a----      17/6/2025  10:26 a. m.          14336 prflbmsg.dll
-a----        1/4/2024  3:22 a. m.          15360 print.exe
-a----      13/8/2025  10:55 a. m.         451072 Print.PrintSupport.Source.dll
-a----      13/8/2025  10:55 a. m.          79872 Print.Workflow.Source.dll
-a----      13/8/2025  10:54 a. m.        3389952 PrintConfig.dll
-a----        1/4/2024  3:22 a. m.          59904 PrintPlatformConfig.dll
-a----      18/5/2025  10:58 a. m.         539136 PrintRenderAPIHost.DLL
-a----      13/8/2025  10:55 a. m.         654336 printui.dll
-a----        1/4/2024  3:22 a. m.          62464 printui.exe
-a----      13/8/2025  10:55 a. m.         496640 PrintWorkflowService.dll
-a----      18/5/2025  10:58 a. m.         111104 PrintWSDAHost.dll
-a----        1/4/2024  3:22 a. m.         130560 prncache.dll
-a----      13/8/2025  10:55 a. m.         223744 prnfldr.dll
-a----      13/8/2025  10:55 a. m.         329728 prnntfy.dll
-a----      13/8/2025  10:55 a. m.         196608 prntvpt.dll
-a----      13/8/2025  10:55 a. m.         110072 profapi.dll
-a----        8/7/2025  4:26 p. m.         150368 profext.dll
-a----      13/8/2025  10:55 a. m.         889456 propsys.dll
-a----        1/4/2024  3:22 a. m.          45056 proquota.exe
-a----       28/2/2025  8:24 a. m.         546816 provcore.dll
-a----       14/3/2025  7:58 p. m.          61440 provisioningcommandscsp.dll
-a----       14/3/2025  7:58 p. m.          50176 provlaunch.exe
-a----       14/3/2025  7:58 p. m.          86528 provmigrate.dll
-a----      18/5/2025  10:58 a. m.         285696 provplatformdesktop.dll
-a----       28/2/2025  8:23 a. m.         241664 provthrd.dll
-a----        1/4/2024  3:22 a. m.         118272 ProximityCommon.dll
-a----        1/4/2024  3:22 a. m.          14848 ProximityCommonPal.dll
-a----        1/4/2024  3:22 a. m.          23552 ProximityRtapiPal.dll
-a----       14/3/2025  7:58 p. m.          69120 prvdmofcomp.dll
-a----        8/7/2025  4:26 p. m.          14848 prxyqry.dll
-a----        1/4/2024  3:22 a. m.          18040 psapi.dll
-a----        1/4/2024  3:22 a. m.             51 pscript.sep
-a----        1/4/2024  3:22 a. m.          71584 PSHED.DLL
-a----      18/5/2025  10:58 a. m.         502784 psisdecd.dll
-a----      17/6/2025  10:27 a. m.          92088 psisrndr.ax
-a----        1/4/2024  3:22 a. m.          43008 PSModuleDiscoveryProvider.dll
-a----      13/8/2025  10:55 a. m.         332288 psr.exe
-a----        1/4/2024  3:22 a. m.          14336 pstorec.dll
-a----      13/8/2025  10:55 a. m.         227840 puiapi.dll
-a----        1/4/2024  3:22 a. m.         363520 puiobj.dll
-a----       28/2/2025  8:24 a. m.          61440 pwrshplugin.dll
-a----        1/4/2024  3:22 a. m.          24576 pwrshsip.dll
-a----        1/4/2024  3:22 a. m.         134656 qasf.dll
-a----        1/4/2024  3:22 a. m.         222720 qcap.dll
-a----       28/2/2025  8:24 a. m.         303104 qdv.dll
-a----      18/5/2025  10:57 a. m.         572928 qdvd.dll
-a----        1/4/2024  3:22 a. m.         580096 qedit.dll
-a----        1/4/2024  3:22 a. m.           2560 qedwipes.dll
-a----      18/5/2025  10:57 a. m.        1506304 quartz.dll
-a----      18/5/2025  10:57 a. m.         151480 Query.dll
-a----      18/5/2025  10:58 a. m.         273408 qwave.dll
-a----        1/4/2024  3:22 a. m.          32768 RacEngn.dll
-a----       28/2/2025  8:24 a. m.         134144 racpldlg.dll
-a----        1/4/2024  3:22 a. m.          92672 radardt.dll
-a----       28/2/2025  8:24 a. m.          65024 radarrs.dll
-a----      17/6/2025  10:27 a. m.         295936 RADCUI.dll
-a----        1/4/2024  3:22 a. m.          13312 rasadhlp.dll
-a----      13/8/2025  10:55 a. m.         987648 rasapi32.dll
-a----      18/5/2025  10:58 a. m.          16384 rasautou.exe
-a----        8/7/2025  4:26 p. m.         178176 raschap.dll
-a----        8/7/2025  4:26 p. m.          87040 raschapext.dll
-a----        1/4/2024  3:22 a. m.           1820 rasctrnm.h
-a----        1/4/2024  3:22 a. m.          19968 rasctrs.dll
-a----        1/4/2024  3:22 a. m.          70656 rasdiag.dll
-a----        8/7/2025  4:26 p. m.          19968 rasdial.exe
-a----        8/7/2025  4:26 p. m.         357888 rasdlg.dll
-a----       28/2/2025  8:24 a. m.         116224 raserver.exe
-a----        8/7/2025  4:26 p. m.         287232 rasgcw.dll
-a----      13/8/2025  10:55 a. m.         172544 rasman.dll
-a----      13/8/2025  10:55 a. m.         308224 rasmontr.dll
-a----      13/8/2025  10:55 a. m.          35840 rasphone.exe
-a----        8/7/2025  4:26 p. m.          57344 rasplap.dll
-a----        8/7/2025  4:26 p. m.         297984 rasppp.dll
-a----        8/7/2025  4:26 p. m.         260096 rastapi.dll
-a----      13/8/2025  10:55 a. m.         585728 rastls.dll
-a----      13/8/2025  10:55 a. m.         284672 rastlsext.dll
-a----      13/8/2025  10:55 a. m.        1688464 rdpbase.dll
-a----        8/7/2025  4:26 p. m.         302752 rdpendp.dll
-a----       28/2/2025  8:24 a. m.          49152 RdpSa.exe
-a----        1/4/2024  3:22 a. m.          34816 RdpSaProxy.exe
-a----        1/4/2024  3:22 a. m.           9728 RdpSaPs.dll
-a----        1/4/2024  3:22 a. m.          28672 RdpSaUacHelper.exe
-a----      13/8/2025  10:55 a. m.        2069888 rdpserverbase.dll
-a----      13/8/2025  10:55 a. m.        1417728 rdpsharercom.dll
-a----        1/4/2024  3:22 a. m.         237568 rdpviewerax.dll
-a----        1/4/2024  3:22 a. m.          43008 rdrleakdiag.exe
-a----       28/2/2025  8:24 a. m.          74240 rdvvmtransport.dll
-a----      13/8/2025  10:55 a. m.         650640 ReAgent.dll
-a----      13/8/2025  10:55 a. m.          88064 ReAgentc.exe
-a----        1/4/2024  3:22 a. m.          12800 recover.exe
-a----        8/7/2025  4:26 p. m.          64512 reg.exe
-a----        1/4/2024  3:22 a. m.         207360 regapi.dll
-a----       28/2/2025  8:24 a. m.          43520 RegCtrl.dll
-a----      13/8/2025  10:55 a. m.         538112 regedit.exe
-a----       28/2/2025  8:24 a. m.          10752 regedt32.exe
-a----       28/2/2025  8:24 a. m.          41984 regini.exe
-a----        1/4/2024  3:22 a. m.          24576 Register-CimProvider.exe
-a----      13/8/2025  10:55 a. m.          76288 regsvr32.exe
-a----        8/7/2025  4:26 p. m.          34640 reguwpapi.dll
-a----      13/8/2025  10:55 a. m.          62976 ReInfo.dll
-a----        1/4/2024  3:22 a. m.         123904 rekeywiz.exe
-a----        1/4/2024  3:22 a. m.          48128 relog.exe
-a----      18/5/2025  10:57 a. m.          76560 remoteaudioendpoint.dll
-a----       28/2/2025  8:24 a. m.          95744 remotepg.dll
-a----      13/8/2025  10:55 a. m.          89600 remotesp.tsp
-a----        1/4/2024  3:22 a. m.          61952 RemoveDeviceContextHandler.dll
-a----        1/4/2024  3:22 a. m.          10240 RemoveDeviceElevated.dll
-a----        1/4/2024  3:22 a. m.           6656 rendezvousSession.tlb
-a----        1/4/2024  3:22 a. m.          19456 replace.exe
-a----       1/4/2024  12:30 p. m.         631104 RESAMPLEDMO.DLL
-a----       28/2/2025  8:24 a. m.         111616 resmon.exe
-a----        1/4/2024  3:22 a. m.          57920 ResourcePolicyClient.dll
-a----        1/4/2024  3:22 a. m.            714 RestartManager.mof
-a----        1/4/2024  3:22 a. m.            176 RestartManagerUninstall.mof
-a----      13/8/2025  10:55 a. m.         353792 resutils.dll
-a----       28/2/2025  8:24 a. m.         159744 rgb9rast.dll
-a----        1/4/2024  3:22 a. m.         498688 riched20.dll
-a----        1/4/2024  3:22 a. m.           8704 riched32.dll
-a----      17/6/2025  10:27 a. m.         530432 RMActivate.exe
-a----      17/6/2025  10:27 a. m.         548352 RMActivate_isv.exe
-a----      17/6/2025  10:27 a. m.         470016 RMActivate_ssp.exe
-a----      17/6/2025  10:27 a. m.         471040 RMActivate_ssp_isv.exe
-a----        8/7/2025  4:26 p. m.         151928 rmclient.dll
-a----      18/5/2025  10:58 a. m.          15872 RmClient.exe
-a----        1/4/2024  3:22 a. m.          11768 rnr20.dll
-a----      13/8/2025  10:55 a. m.         184832 Robocopy.exe
-a----       14/3/2025  7:58 p. m.         184440 rometadata.dll
-a----       28/2/2025  8:24 a. m.          19968 ROUTE.EXE
-a----        1/4/2024  3:22 a. m.         157696 rpchttp.dll
-a----        1/4/2024  3:22 a. m.           9216 RpcNs4.dll
-a----      13/8/2025  10:55 a. m.          84992 rpcnsh.dll
-a----       28/2/2025  8:24 a. m.          27136 RpcPing.exe
-a----      13/8/2025  10:55 a. m.         772208 rpcrt4.dll
-a----      13/8/2025  10:55 a. m.          57408 RpcRtRemote.dll
-a----       1/4/2024  12:30 p. m.          41984 rrinstaller.exe
-a----      13/8/2025  10:55 a. m.         203024 rsaenh.dll
-a----        1/4/2024  3:22 a. m.         130048 rshx32.dll
-a----       1/4/2024  12:30 p. m.          43566 rsop.msc
-a----        8/7/2025  4:26 p. m.         201728 RstrtMgr.dll
-a----      13/8/2025  10:55 a. m.         131584 rtffilt.dll
-a----       14/5/2025  6:39 p. m.         268248 RTHDASIO.dll
-a----        8/7/2025  4:26 p. m.         164352 rtm.dll
-a----        1/4/2024  3:22 a. m.         915296 rtmcodecs.dll
-a----      18/5/2025  10:58 a. m.         364544 RTMediaFrame.dll
-a----        1/4/2024  3:22 a. m.          55376 rtmmvrortc.dll
-a----        1/4/2024  3:22 a. m.         980320 rtmpal.dll
-a----        1/4/2024  3:22 a. m.        3860832 rtmpltfm.dll
-a----       28/2/2025  8:24 a. m.          58880 rtutils.dll
-a----      13/8/2025  10:55 a. m.         212312 RTWorkQ.dll
-a----        1/4/2024  3:22 a. m.          18944 runas.exe
-a----      17/6/2025  10:26 a. m.          42496 rundll32.exe
-a----        1/4/2024  3:22 a. m.          25088 RunLegacyCPLElevated.exe
-a----      13/8/2025  10:55 a. m.          96256 runonce.exe
-a----      13/8/2025  10:55 a. m.          74752 samcli.dll
-a----      13/8/2025  10:55 a. m.         105984 samlib.dll
-a----       14/3/2025  7:58 p. m.          10240 sas.dll
-a----      13/8/2025  10:55 a. m.         761344 sbe.dll
-a----       28/2/2025  8:24 a. m.         160768 sbeio.dll
-a----        1/4/2024  3:22 a. m.          66048 sberes.dll
-a----        8/7/2025  4:26 p. m.          66048 sc.exe
-a----        1/4/2024  3:22 a. m.         249856 scansetting.dll
-a----       14/3/2025  7:58 p. m.          69120 SCardDlg.dll
-a----      18/5/2025  10:58 a. m.         259072 scecli.dll
-a----      13/8/2025  10:55 a. m.         452096 scesrv.dll
-a----      13/8/2025  10:55 a. m.         557056 schannel.dll
-a----        1/4/2024  3:22 a. m.          18432 schedcli.dll
-a----      17/6/2025  10:26 a. m.         230912 schtasks.exe
-a----       28/2/2025  8:24 a. m.         256512 scksp.dll
-a----        1/4/2024  3:22 a. m.          73216 scripto.dll
-a----        1/4/2024  3:22 a. m.          34304 scrnsave.scr
-a----      13/8/2025  10:55 a. m.         197120 scrobj.dll
-a----       1/4/2024  12:30 p. m.         471552 scrptadm.dll
-a----      13/8/2025  10:55 a. m.         175616 scrrun.dll
-a----      13/8/2025  10:55 a. m.         226304 sdbinst.exe
-a----       28/2/2025  8:24 a. m.          64512 sdchange.exe
-a----        8/7/2025  4:26 p. m.         243712 sdiageng.dll
-a----        1/4/2024  3:22 a. m.          43520 sdiagnhost.exe
-a----        1/4/2024  3:22 a. m.         151552 sdiagprv.dll
-a----       14/3/2025  7:58 p. m.         444928 sdohlp.dll
-a----      13/8/2025  10:55 a. m.         331264 Search.ProtocolHandler.MAPI2.dll
-a----      13/8/2025  10:55 a. m.         408064 SearchFilterHost.exe
-a----      13/8/2025  10:55 a. m.         480768 SearchFolder.dll
-a----      13/8/2025  10:55 a. m.         815616 SearchIndexer.exe
-a----      13/8/2025  10:55 a. m.         680960 SearchIndexerCore.dll
-a----      13/8/2025  10:55 a. m.         545792 SearchProtocolHost.exe
-a----       28/2/2025  8:24 a. m.          38912 SecEdit.exe
-a----      13/8/2025  10:55 a. m.         529504 sechost.dll
-a----      17/6/2025  10:27 a. m.         342016 secproc.dll
-a----        8/7/2025  4:26 p. m.         339968 secproc_isv.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp.dll
-a----      17/6/2025  10:27 a. m.          92160 secproc_ssp_isv.dll
-a----        1/4/2024  3:22 a. m.          20992 secur32.dll
-a----        1/4/2024  3:22 a. m.           5120 security.dll
-a----        1/4/2024  3:22 a. m.           5783 SecurityAndMaintenance.png
-a----        1/4/2024  3:22 a. m.           2613 SecurityAndMaintenance_Alert.png
-a----        1/4/2024  3:22 a. m.           6873 SecurityAndMaintenance_Error.png
-a----       28/2/2025  8:24 a. m.          26312 SecurityCenterBrokerPS.dll
-a----       14/3/2025  7:58 p. m.          19968 SEMgrPS.dll
-a----      13/8/2025  10:55 a. m.         185856 sendmail.dll
-a----        1/4/2024  3:22 a. m.          11776 SensApi.dll
-a----        8/7/2025  4:26 p. m.         321024 SensorsApi.dll
-a----        1/4/2024  3:22 a. m.           2560 SensorsCpl.dll
-a----       14/3/2025  7:58 p. m.          92080 SensorsNativeApi.dll
-a----      13/8/2025  10:55 a. m.         270704 SensorsNativeApi.V2.dll
-a----      13/8/2025  10:55 a. m.         184472 SensorsUtilsV2.dll
-a----        1/4/2024  3:22 a. m.          16384 serialui.dll
-a----        1/4/2024  3:22 a. m.          92746 services.msc
-a----      13/8/2025  10:55 a. m.         749504 ServicingCommon.dll
-a----       28/2/2025  8:24 a. m.          19456 serwvdrv.dll
-a----      13/8/2025  10:55 a. m.         511488 SessEnv.dll
-a----        6/8/2023  8:58 p. m.         528160 SET2D35.tmp
-a----      18/5/2025  10:58 a. m.         113664 sethc.exe
-a----      17/6/2025  10:27 a. m.          34304 SettingSyncDownloadHelper.dll
-a----      17/6/2025  10:27 a. m.          26624 setup16.exe
-a----      13/8/2025  10:55 a. m.        4551960 setupapi.dll
-a----        8/7/2025  4:26 p. m.         144808 setupcl.dll
-a----      13/8/2025  10:55 a. m.         130048 setupcln.dll
-a----      13/8/2025  10:55 a. m.         228864 setupugc.exe
-a----        1/4/2024  3:22 a. m.          48128 setx.exe
-a----        1/4/2024  3:22 a. m.          12280 sfc.dll
-a----      13/8/2025  10:55 a. m.          70144 sfc.exe
-a----        1/4/2024  3:22 a. m.          21176 sfc_os.dll
-a----        8/7/2025  4:26 p. m.         117248 shacct.dll
-a----        8/7/2025  4:26 p. m.          64512 shacctprofile.dll
-a----      13/8/2025  10:55 a. m.         596992 ShareHost.dll
-a----      13/8/2025  10:55 a. m.         837288 SHCore.dll
-a----      13/8/2025  10:55 a. m.         512000 shdocvw.dll
-a----      13/8/2025  10:55 a. m.        6484176 shell32.dll
-a----      13/8/2025  10:55 a. m.         507392 ShellCommonCommonProxyStub.dll
-a----        1/4/2024  3:22 a. m.         108032 shellstyle.dll
-a----        1/4/2024  3:22 a. m.           9216 shfolder.dll
-a----        1/4/2024  3:22 a. m.          24064 shgina.dll
-a----        1/4/2024  3:22 a. m.          16740 ShiftJIS.uce
-a----       28/2/2025  8:24 a. m.           6144 shimeng.dll
-a----       28/2/2025  8:24 a. m.          30208 shimgvw.dll
-a----      13/8/2025  10:55 a. m.         342456 shlwapi.dll
-a----        1/4/2024  3:22 a. m.          18944 shpafact.dll
-a----      17/6/2025  10:27 a. m.          47616 shrpubw.exe
-a----        1/4/2024  3:22 a. m.         115712 shsetup.dll
-a----      13/8/2025  10:55 a. m.         227328 shsvcs.dll
-a----        1/4/2024  3:22 a. m.          22016 shunimpl.dll
-a----        1/4/2024  3:22 a. m.          24064 shutdown.exe
-a----        1/4/2024  3:22 a. m.          25600 shutdownext.dll
-a----      17/6/2025  10:27 a. m.         450048 shwebsvc.dll
-a----       28/2/2025  8:24 a. m.          43008 signdrv.dll
-a----        8/7/2025  4:26 p. m.         145920 SimAuth.dll
-a----        8/7/2025  4:26 p. m.          99840 SimCfg.dll
-a----        1/4/2024  3:22 a. m.           8192 simpdata.tlb
-a----       28/2/2025  8:24 a. m.         169376 slc.dll
-a----        8/7/2025  4:26 p. m.          21504 slcext.dll
-a----        1/4/2024  3:22 a. m.         145712 slmgr.vbs
-a----        1/4/2024  3:22 a. m.          81920 slwga.dll
-a----      13/8/2025  10:55 a. m.         671232 SmartcardCredentialProvider.dll
-a----        8/7/2025  4:26 p. m.        4009376 smartscreen.dll
-a----        8/7/2025  4:26 p. m.          63488 smartscreenps.dll
-a----        1/4/2024  3:22 a. m.          89088 SMBHelperClass.dll
-a----      13/8/2025  10:55 a. m.          53144 smphost.dll
-a----       28/2/2025  8:24 a. m.         245424 SndVol.exe
-a----        8/7/2025  4:26 p. m.         222720 SndVolSSO.dll
-a----       28/2/2025  8:24 a. m.          26112 snmpapi.dll
-a----        1/4/2024  3:22 a. m.          93184 socialapis.dll
-a----      13/8/2025  10:55 a. m.         192512 softkbd.dll
-a----        1/4/2024  3:22 a. m.          10752 softpub.dll
-a----        1/4/2024  3:22 a. m.          24064 sort.exe
-a----        1/4/2024  3:22 a. m.          41472 SortServer2003Compat.dll
-a----        1/4/2024  3:22 a. m.          44544 SortWindows61.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows62.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows63.dll
-a----        1/4/2024  3:22 a. m.          60416 SortWindows64.dll
-a----        1/4/2024  3:22 a. m.          56320 SortWindows6Compat.dll
-a----      18/5/2025  10:57 a. m.         142848 SpatialAudioLicenseSrv.exe
-a----      17/6/2025  10:27 a. m.          95744 spbcd.dll
-a----       28/2/2025  8:24 a. m.          92672 spfileq.dll
-a----        1/4/2024  3:22 a. m.          84480 spinf.dll
-a----        1/4/2024  3:22 a. m.           9728 spnet.dll
-a----        8/7/2025  4:26 p. m.          77312 spopk.dll
-a----       28/2/2025  8:24 a. m.         220160 spp.dll
-a----      13/8/2025  10:55 a. m.         112640 sppc.dll
-a----        8/7/2025  4:26 p. m.         614400 sppcext.dll
-a----      17/6/2025  10:27 a. m.         328704 sppcomapi.dll
-a----        8/7/2025  4:26 p. m.         132096 sppwmi.dll
-a----        1/4/2024  3:22 a. m.          12800 spwinsat.dll
-a----      18/5/2025  10:58 a. m.         430000 spwizeng.dll
-a----       28/2/2025  8:24 a. m.          11776 spwmp.dll
-a----       8/10/2022  6:33 a. m.          26289 SQLServerManager16.msc
-a----      18/5/2025  10:58 a. m.         691712 sqlsrv32.dll
-a----        1/4/2024  3:22 a. m.          94208 sqlsrv32.rll
-a----        1/4/2024  3:22 a. m.         188768 sqlunirl.dll
-a----        1/4/2024  3:22 a. m.          17760 sqlwid.dll
-a----        1/4/2024  3:22 a. m.          43872 sqlwoa.dll
-a----       28/2/2025  8:24 a. m.          44888 sqmapi.dll
-a----      13/8/2025  10:54 a. m.         254976 srchadmin.dll
-a----      17/6/2025  10:27 a. m.          61952 srclient.dll
-a----        1/4/2024  3:22 a. m.          16384 srdelayed.exe
-a----       1/4/2024  12:30 p. m.         279040 srm.dll
-a----       1/4/2024  12:30 p. m.         936448 srmclient.dll
-a----       1/4/2024  12:30 p. m.          90112 srmlib.dll
-a----        1/4/2024  3:22 a. m.          11292 srms-apr-v.dat
-a----        1/4/2024  3:22 a. m.          19485 srms-apr.dat
-a----       28/2/2025  8:24 a. m.         480768 srmscan.dll
-a----       1/4/2024  12:30 p. m.         131584 srmshell.dll
-a----       14/3/2025  7:57 p. m.         201728 srmstormod.dll
-a----       1/4/2024  12:30 p. m.          69632 srmtrace.dll
-a----       1/4/2024  12:30 p. m.          15360 srm_ps.dll
-a----      17/6/2025  10:26 a. m.         156672 srpapi.dll
-a----       1/4/2024  12:30 p. m.          33280 SrpUxNativeSnapIn.dll
-a----       28/2/2025  8:24 a. m.          50176 srumapi.dll
-a----      13/8/2025  10:55 a. m.         274432 srumsvc.dll
-a----        1/4/2024  3:22 a. m.          82112 srvcli.dll
-a----       28/2/2025  8:24 a. m.          39424 sscore.dll
-a----      17/6/2025  10:26 a. m.         101888 ssdm.dll
-a----      13/8/2025  10:55 a. m.          49152 ssdpapi.dll
-a----        8/7/2025  4:26 p. m.         166896 sspicli.dll
-a----      17/6/2025  10:26 a. m.         119224 SSShim.dll
-a----        1/4/2024  3:22 a. m.          67072 sstpcfg.dll
-a----        1/4/2024  3:22 a. m.          22016 Startupscan.dll
-a----      13/8/2025  10:55 a. m.         679744 StateRepository.Core.dll
-a----        1/4/2024  3:22 a. m.          54784 stclient.dll
-a----        1/4/2024  3:22 a. m.          18432 stdole2.tlb
-a----        1/4/2024  3:22 a. m.           7168 stdole32.tlb
-a----      18/5/2025  10:58 a. m.         252928 sti.dll
-a----      13/8/2025  10:55 a. m.         340480 stobject.dll
-a----        1/4/2024  3:22 a. m.           8960 storage.dll
-a----        1/4/2024  3:22 a. m.          88576 StorageContextHandler.dll
-a----      13/8/2025  10:55 a. m.        2103296 storagewmi.dll
-a----        1/4/2024  3:22 a. m.          22016 storagewmi_passthru.dll
-a----      17/6/2025  10:27 a. m.         143360 stordiag.exe
-a----       28/2/2025  8:24 a. m.          58368 Storprop.dll
-a----      13/8/2025  10:55 a. m.         620352 StructuredQuery.dll
-a----        1/4/2024  3:22 a. m.          93702 SubRange.uce
-a----        1/4/2024  3:22 a. m.          15360 subst.exe
-a----      18/5/2025  10:58 a. m.         140800 sud.dll
-a----       28/2/2025  8:24 a. m.         936368 sudo.exe
-a----      17/6/2025  10:27 a. m.          53320 svchost.exe
-a----       28/2/2025  8:24 a. m.          28672 sxproxy.dll
-a----        1/4/2024  3:22 a. m.         533136 sxs.dll
-a----       28/2/2025  8:24 a. m.          20480 sxshared.dll
-a----        1/4/2024  3:22 a. m.          28672 sxsstore.dll
-a----        1/4/2024  3:22 a. m.          33792 sxstrace.exe
-a----      18/5/2025  10:58 a. m.         407552 SyncCenter.dll
-a----      31/3/2024  12:44 p. m.         494080 SyncController.dll
-a----        1/4/2024  3:22 a. m.          40960 SyncHost.exe
-a----        1/4/2024  3:22 a. m.          13312 SyncHostps.dll
-a----        1/4/2024  3:22 a. m.         356864 SyncInfrastructure.dll
-a----        1/4/2024  3:22 a. m.          17920 SyncInfrastructureps.dll
-a----      31/3/2024  12:47 p. m.          52224 SyncProxy.dll
-a----        1/4/2024  3:22 a. m.          64000 Syncreg.dll
-a----      17/6/2025  10:26 a. m.           2560 SyncRes.dll
-a----      13/8/2025  10:55 a. m.         308224 SyncSettings.dll
-a----       28/2/2025  8:24 a. m.         312320 syncutil.dll
-a----        8/7/2025  4:26 p. m.         121344 sysdm.cpl
-a----      13/8/2025  10:55 a. m.         402432 sysmon.ocx
-a----        1/4/2024  3:22 a. m.           3317 sysprint.sep
-a----        1/4/2024  3:22 a. m.           3666 sysprtj.sep
-a----        1/4/2024  3:22 a. m.          28672 syssetup.dll
-a----      18/5/2025  10:58 a. m.          88576 systemcpl.dll
-a----        1/4/2024  3:22 a. m.          25600 SystemEventsBrokerClient.dll
-a----      17/6/2025  10:27 a. m.          84992 systeminfo.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesAdvanced.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesComputerName.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesDataExecutionPrevention.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesHardware.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesPerformance.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesProtection.exe
-a----        1/4/2024  3:22 a. m.          82944 SystemPropertiesRemote.exe
-a----      13/8/2025  10:55 a. m.         932248 SystemSettings.DataModel.dll
-a----        1/4/2024  3:22 a. m.          46592 SystemSupportInfo.dll
-a----      18/5/2025  10:57 a. m.          75264 SystemUWPLauncher.exe
-a----        1/4/2024  3:22 a. m.          10240 systray.exe
-a----        1/4/2024  3:22 a. m.         141824 t2embed.dll
-a----        1/4/2024  3:22 a. m.          53760 takeown.exe
-a----      13/8/2025  10:55 a. m.         866304 tapi3.dll
-a----      13/8/2025  10:55 a. m.         202240 tapi32.dll
-a----        1/4/2024  3:22 a. m.          62896 TapiMigPlugin.dll
-a----      17/6/2025  10:27 a. m.          10752 tapiperf.dll
-a----      13/8/2025  10:55 a. m.         276992 tapisrv.dll
-a----        1/4/2024  3:22 a. m.          10240 TapiSysprep.dll
-a----      17/6/2025  10:27 a. m.           2560 tapiui.dll
-a----        1/4/2024  3:22 a. m.          13312 TapiUnattend.exe
-a----      13/8/2025  10:54 a. m.          47104 tar.exe
-a----       28/2/2025  8:24 a. m.         294912 TaskApis.dll
-a----      17/6/2025  10:27 a. m.         355328 taskcomp.dll
-a----        1/4/2024  3:22 a. m.          76288 taskkill.exe
-a----        1/4/2024  3:22 a. m.          82432 tasklist.exe
-a----      13/8/2025  10:55 a. m.         764928 TaskManagerDataLayer.dll
-a----      13/8/2025  10:55 a. m.        4542104 Taskmgr.exe
-a----       28/2/2025  8:24 a. m.         531016 taskschd.dll
-a----        1/4/2024  3:22 a. m.         145059 taskschd.msc
-a----        1/4/2024  3:22 a. m.          33280 TaskSchdPS.dll
-a----      18/5/2025  10:58 a. m.          61440 tbauth.dll
-a----      13/8/2025  10:55 a. m.          78088 tbs.dll
-a----        1/4/2024  3:22 a. m.          14848 tcmsetup.exe
-a----      18/5/2025  10:58 a. m.           1760 tcpbidi.xml
-a----      13/8/2025  10:55 a. m.         246784 tcpipcfg.dll
-a----        1/4/2024  3:22 a. m.          32768 tcpmib.dll
-a----      13/8/2025  10:55 a. m.         114176 tcpmonui.dll
-a----       28/2/2025  8:24 a. m.          10752 TCPSVCS.EXE
-a----        1/4/2024  3:22 a. m.          75776 tdc.ocx
-a----       28/2/2025  8:23 a. m.         359424 tdh.dll
-a----      13/8/2025  10:55 a. m.         508416 tdhres.dll
-a----        1/4/2024  2:21 a. m.         261248 TEEManagement.dll
-a----      17/6/2025  10:27 a. m.         107520 telephon.cpl
-a----       28/2/2025  8:24 a. m.          82432 TempSignedLicenseExchangeTask.dll
-a----        8/7/2025  4:27 p. m.          86944 TenantRestrictionsPlugin.dll
-a----        1/4/2024  3:22 a. m.         367616 termmgr.dll
-a----      18/5/2025  10:57 a. m.          68608 tetheringclient.dll
-a----      13/8/2025  10:55 a. m.        1086776 TextInputFramework.dll
-a----      13/8/2025  10:55 a. m.         445952 TextInputMethodFormatter.dll
-a----      17/6/2025  10:26 a. m.         675664 TextShaping.dll
-a----      17/6/2025  10:27 a. m.         427520 themecpl.dll
-a----      13/8/2025  10:55 a. m.         430080 themeui.dll
-a----        1/4/2024  3:22 a. m.          58368 threadpoolwinrt.dll
-a----      18/5/2025  10:58 a. m.         332728 thumbcache.dll
-a----        1/4/2024  3:22 a. m.          51200 ThumbnailExtractionHost.exe
-a----      13/8/2025  10:55 a. m.         503296 TileDataRepository.dll
-a----      17/6/2025  10:27 a. m.         182272 timedate.cpl
-a----        1/4/2024  3:22 a. m.           9728 TimeDateMUICallback.dll
-a----        1/4/2024  3:22 a. m.          26112 timeout.exe
-a----      17/6/2025  10:27 a. m.          33792 tlscsp.dll
-a----        1/4/2024  3:22 a. m.          41984 tokenbinding.dll
-a----        8/7/2025  4:26 p. m.        1272320 TokenBroker.dll
-a----       28/2/2025  8:24 a. m.          41472 TokenBrokerCookies.exe
-a----      17/6/2025  10:27 a. m.          60416 TokenBrokerUI.dll
-a----        1/4/2024  3:22 a. m.         144862 tpm.msc
-a----      13/8/2025  10:55 a. m.           3584 TpmCertResources.dll
-a----        1/4/2024  3:22 a. m.          42496 tpmcompc.dll
-a----      13/8/2025  10:55 a. m.        1295360 TpmCoreProvisioning.dll
-a----        1/4/2024  3:22 a. m.          61952 TpmInit.exe
-a----      13/8/2025  10:55 a. m.         324096 TpmTool.exe
-a----      13/8/2025  10:55 a. m.        2916864 tquery.dll
-a----       28/2/2025  8:24 a. m.         363008 tracerpt.exe
-a----       28/2/2025  8:24 a. m.          15360 TRACERT.EXE
-a----        1/4/2024  3:22 a. m.          36352 traffic.dll
-a----        1/4/2024  3:22 a. m.          17920 tree.com
-a----        1/4/2024  3:22 a. m.          94720 TrustedSignalCredProv.dll
-a----        1/4/2024  3:22 a. m.          16384 tsbyuv.dll
-a----        8/7/2025  4:26 p. m.          56320 tsgqec.dll
-a----        1/4/2024  3:22 a. m.         368880 tsmf.dll
-a----        8/7/2025  4:26 p. m.         119296 TSpkg.dll
-a----        1/4/2024  3:22 a. m.          58368 TSTheme.exe
-a----      17/6/2025  10:27 a. m.         937472 TSWorkspace.dll
-a----      18/5/2025  10:58 a. m.         249424 ttdinject.exe
-a----      18/5/2025  10:58 a. m.          42800 ttdloader.dll
-a----      18/5/2025  10:58 a. m.          55728 ttdplm.dll
-a----      18/5/2025  10:58 a. m.         699816 ttdrecord.dll
-a----      18/5/2025  10:58 a. m.        1195656 ttdrecordcpu.dll
-a----        8/7/2025  4:26 p. m.         271360 TtlsAuth.dll
-a----        8/7/2025  4:26 p. m.         144896 TtlsCfg.dll
-a----       28/2/2025  8:23 a. m.         133632 TtlsExt.dll
-a----      18/5/2025  10:58 a. m.         113040 tttracer.exe
-a----       28/2/2025  8:24 a. m.          48128 tvratings.dll
-a----      13/8/2025  10:55 a. m.         194560 twext.dll
-a----      13/8/2025  10:55 a. m.        1943072 twinapi.appcore.dll
-a----        8/7/2025  4:26 p. m.         589824 twinapi.dll
-a----      13/8/2025  10:55 a. m.         670720 twinui.appcore.dll
-a----      13/8/2025  10:55 a. m.        4358656 twinui.dll
-a----       28/2/2025  8:24 a. m.          97280 txflog.dll
-a----        1/4/2024  3:22 a. m.          12288 txfw32.dll
-a----        1/4/2024  3:22 a. m.           8960 typelib.dll
-a----       28/2/2025  8:24 a. m.          50688 typeperf.exe
-a----        8/7/2025  4:26 p. m.         154112 tzautoupdate.dll
-a----       14/3/2025  7:58 p. m.           2560 tzres.dll
-a----        1/4/2024  3:22 a. m.          33792 tzutil.exe
-a----      13/8/2025  10:55 a. m.        1114152 ucrtbase.dll
-a----       12/3/2025  3:26 a. m.        1522232 ucrtbased.dll
-a----        1/4/2024  3:22 a. m.         729000 ucrtbase_clr0400.dll
-a----      13/8/2025  10:55 a. m.          59392 udhisapi.dll
-a----        1/4/2024  3:22 a. m.           3420 UevCustomActionTypes.tlb
-a----       28/2/2025  8:23 a. m.          96768 uexfat.dll
-a----       28/2/2025  8:23 a. m.         124416 ufat.dll
-a----      13/8/2025  10:55 a. m.         759808 UiaManager.dll
-a----        1/4/2024  3:22 a. m.         237568 UIAnimation.dll
-a----      13/8/2025  10:55 a. m.        3429376 UIAutomationCore.dll
-a----        1/4/2024  3:22 a. m.          34816 uicom.dll
-a----      17/6/2025  10:27 a. m.          10240 UIManagerBrokerps.dll
-a----      13/8/2025  10:55 a. m.         394752 uireng.dll
-a----        1/4/2024  3:22 a. m.        3474944 UIRibbon.dll
-a----        1/4/2024  3:22 a. m.         154032 ulib.dll
-a----        1/4/2024  3:22 a. m.          17408 umdmxfrm.dll
-a----       28/2/2025  8:24 a. m.          51608 umpdc.dll
-a----      18/5/2025  10:57 a. m.          84992 unenrollhook.dll
-a----       28/2/2025  8:24 a. m.         256512 unimdm.tsp
-a----        1/4/2024  3:22 a. m.          63488 unimdmat.dll
-a----       28/2/2025  8:24 a. m.          18432 uniplat.dll
-a----      18/5/2025  10:58 a. m.         931840 Unistore.dll
-a----       28/2/2025  8:24 a. m.          50688 unlodctr.exe
-a----       28/2/2025  8:24 a. m.         204800 unregmp2.exe
-a----        1/4/2024  3:22 a. m.         553472 untfs.dll
-a----      17/6/2025  10:26 a. m.         431560 UpdateCompression.dll
-a----      13/8/2025  10:55 a. m.         354816 upnp.dll
-a----      13/8/2025  10:55 a. m.          36352 upnpcont.exe
-a----      13/8/2025  10:55 a. m.         385536 upnphost.dll
-a----      13/8/2025  10:55 a. m.        1169408 uReFS.dll
-a----       28/2/2025  8:24 a. m.         453120 uReFSv1.dll
-a----        1/4/2024  3:22 a. m.          25088 ureg.dll
-a----        1/4/2024  3:22 a. m.         310784 url.dll
-a----      13/8/2025  10:55 a. m.        1706496 urlmon.dll
-a----        8/7/2025  4:26 p. m.          93696 usbceip.dll
-a----       28/2/2025  8:24 a. m.          12288 usbperf.dll
-a----        1/4/2024  3:22 a. m.          76800 usbui.dll
-a----      17/6/2025  10:27 a. m.           4608 user.exe
-a----      13/8/2025  10:55 a. m.        1850656 user32.dll
-a----        1/4/2024  3:22 a. m.          44320 UserAccountBroker.exe
-a----      13/8/2025  10:55 a. m.         127488 UserAccountControlSettings.dll
-a----      18/5/2025  10:58 a. m.         123904 UserAccountControlSettings.exe
-a----      13/8/2025  10:55 a. m.         171520 useractivitybroker.dll
-a----      13/8/2025  10:55 a. m.         607232 usercpl.dll
-a----       28/2/2025  8:24 a. m.           8192 UserDataAccessRes.dll
-a----       28/2/2025  8:24 a. m.         281600 UserDataAccountApis.dll
-a----       28/2/2025  8:24 a. m.          37376 UserDataLanguageUtil.dll
-a----       28/2/2025  8:24 a. m.          52736 UserDataPlatformHelperUtil.dll
-a----      18/5/2025  10:58 a. m.          97280 UserDataTimeUtil.dll
-a----       28/2/2025  8:24 a. m.          37888 UserDataTypeHelperUtil.dll
-a----      17/6/2025  10:27 a. m.         152576 UserDeviceRegistration.dll
-a----      17/6/2025  10:27 a. m.         262144 UserDeviceRegistration.Ngc.dll
-a----       28/2/2025  8:24 a. m.         121440 userenv.dll
-a----        8/7/2025  4:26 p. m.         110080 userinit.exe
-a----        1/4/2024  3:22 a. m.          37376 userinitext.dll
-a----      18/5/2025  10:57 a. m.          64000 UserLanguageProfileCallback.dll
-a----       28/2/2025  8:24 a. m.          63080 usermgrcli.dll
-a----      18/5/2025  10:57 a. m.         257024 UserMgrProxy.dll
-a----        1/4/2024  3:22 a. m.          27648 usk.rs
-a----      13/8/2025  10:55 a. m.          98304 usoapi.dll
-a----        1/4/2024  3:22 a. m.          78336 usp10.dll
-a----        1/4/2024  3:22 a. m.          41472 ustprov.dll
-a----       28/2/2025  8:24 a. m.          31664 utcapi.dll
-a----        1/4/2024  3:22 a. m.          42824 utildll.dll
-a----      13/8/2025  10:55 a. m.         279040 Utilman.exe
-a----        1/4/2024  3:22 a. m.         143360 uudf.dll
-a----      13/8/2025  10:55 a. m.         116224 UXInit.dll
-a----       28/2/2025  8:24 a. m.         122296 uxlib.dll
-a----       28/2/2025  8:24 a. m.          12744 uxlibres.dll
-a----      13/8/2025  10:55 a. m.         518144 uxtheme.dll
-a----       14/3/2025  7:58 p. m.         261120 Vault.dll
-a----       28/2/2025  8:23 a. m.         218624 vaultcli.dll
-a----        1/4/2024  3:22 a. m.          30749 vbajet32.dll
-a----        1/4/2024  3:22 a. m.         162736 VBICodec.ax
-a----        1/4/2024  3:22 a. m.          51616 vbisurf.ax
-a----      13/8/2025  10:55 a. m.         569856 vbscript.dll
-a----       11/6/2025  5:25 a. m.         383616 vcamp140.dll
-a----      20/10/2024  3:58 p. m.         762424 vcamp140d.dll
-a----       28/2/2025  8:24 a. m.         147968 VCardParser.dll
-a----       26/7/2012  6:08 p. m.         251864 vccorlib110.dll
-a----       5/10/2013  1:38 a. m.         247984 vccorlib120.dll
-a----       11/6/2025  5:25 a. m.         287360 vccorlib140.dll
-a----      20/10/2024  3:58 p. m.        1278520 vccorlib140d.dll
-a----       11/6/2025  5:25 a. m.         163488 vcomp140.dll
-a----      20/10/2024  3:58 p. m.         171576 vcomp140d.dll
-a----       11/6/2025  5:25 a. m.          91216 vcruntime140.dll
-a----      20/10/2024  3:58 p. m.         116280 vcruntime140d.dll
-a----        1/4/2024  3:22 a. m.          79776 vcruntime140_clr0400.dll
-a----       11/6/2025  5:25 a. m.          36000 vcruntime140_threads.dll
-a----        1/4/2024  3:22 a. m.          18432 vdmdbg.dll
-a----       28/2/2025  8:23 a. m.          36864 vds_ps.dll
-a----        1/4/2024  3:22 a. m.          12288 verclsid.exe
-a----       28/2/2025  8:24 a. m.         352704 verifier.dll
-a----        1/4/2024  3:22 a. m.         159232 verifiergui.exe
-a----        1/4/2024  3:22 a. m.          28976 version.dll
-a----       12/3/2025  3:19 a. m.         373624 vfbasics.dll
-a----       12/3/2025  3:19 a. m.          64168 vfcompat.dll
-a----       12/3/2025  3:19 a. m.          37872 vfcuzz.dll
-a----       12/3/2025  3:19 a. m.         237800 vfluapriv.dll
-a----       12/3/2025  3:19 a. m.          81200 vfnet.dll
-a----       12/3/2025  3:19 a. m.          36336 vfntlmless.dll
-a----       12/3/2025  3:19 a. m.          59560 vfnws.dll
-a----       12/3/2025  3:19 a. m.         316304 vfprint.dll
-a----       12/3/2025  3:19 a. m.         817848 vfprintpthelper.dll
-a----       12/3/2025  3:26 a. m.          87992 vfrdvcompat.dll
-a----       28/2/2025  8:24 a. m.          60416 vfwwdm32.dll
-a----        1/4/2024  3:22 a. m.          41792 vidcap.ax
-a----        8/7/2025  4:26 p. m.         104840 VIDRESZR.DLL
-a----       28/2/2025  8:24 a. m.          63792 virtdisk.dll
-a----      17/6/2025  10:26 a. m.          94208 VirtualSurroundApo.dll
-a----        1/4/2024  3:22 a. m.          79360 VoiceActivationManager.dll
-a----      17/6/2025  10:27 a. m.         161792 VoipRT.dll
-a----        1/4/2024  3:22 a. m.          44544 vpnikeapi.dll
-a----       12/3/2025  3:19 a. m.         170568 vrfcore.dll
-a----      18/5/2025  10:58 a. m.          11264 VscMgrPS.dll
-a----       12/3/2025  3:26 a. m.          57408 VSD3DRefDebug.dll
-a----       14/3/2025  7:58 p. m.        1191424 vssapi.dll
-a----       28/2/2025  8:24 a. m.          60416 vsstrace.dll
-a----        1/4/2024  3:22 a. m.          24576 vss_ps.dll
-a----        1/4/2024  6:56 p. m.        1305104 vulkan-1-999-0-0-0.dll
-a----       17/6/2025  4:11 p. m.        1240024 vulkan-1.dll
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo-1-999-0-0-0.exe
-a----        1/4/2024  6:56 p. m.        1673344 vulkaninfo.exe
-a----      17/6/2025  10:27 a. m.         222720 w32tm.exe
-a----        1/4/2024  3:22 a. m.          29184 w32topl.dll
-a----        1/4/2024  3:22 a. m.          61440 WABSyncProvider.dll
-a----        1/4/2024  3:22 a. m.          33792 waitfor.exe
-a----        8/7/2025  4:26 p. m.          33792 WalletBackgroundServiceProxy.dll
-a----        1/4/2024  3:22 a. m.          32256 WalletProxy.dll
-a----       28/2/2025  8:24 a. m.         227840 wavemsp.dll
-a----        1/4/2024  3:22 a. m.         399360 wbemcomn.dll
-a----      18/5/2025  10:58 a. m.         133632 wcmapi.dll
-a----       28/2/2025  8:24 a. m.         117248 WcnApi.dll
-a----      13/8/2025  10:55 a. m.         302080 wcnwiz.dll
-a----        8/7/2025  4:26 p. m.         664576 wdc.dll
-a----      13/8/2025  10:55 a. m.          84480 wdi.dll
-a----      13/8/2025  10:55 a. m.         261120 wdigest.dll
-a----       28/2/2025  8:23 a. m.         223232 wdmaud.drv
-a----        1/4/2024  3:22 a. m.         213296 wdscore.dll
-a----        1/4/2024  3:22 a. m.           4608 WEB.rs
-a----      13/8/2025  10:55 a. m.        1568768 webauthn.dll
-a----      18/5/2025  10:58 a. m.         837120 WebcamUi.dll
-a----        1/4/2024  3:22 a. m.         240640 webcheck.dll
-a----        1/4/2024  3:22 a. m.         194048 WebClnt.dll
-a----      13/8/2025  10:55 a. m.         599656 webio.dll
-a----        8/7/2025  4:26 p. m.         874496 webplatstorageserver.dll
-a----      13/8/2025  10:55 a. m.        1033064 webservices.dll
-a----      18/5/2025  10:58 a. m.          38400 Websocket.dll
-a----        1/4/2024  3:22 a. m.          59904 wecapi.dll
-a----        1/4/2024  3:22 a. m.          84992 wecutil.exe
-a----      13/8/2025  10:55 a. m.         832112 wer.dll
-a----      13/8/2025  10:55 a. m.          41984 werdiagcontroller.dll
-a----      13/8/2025  10:55 a. m.          27904 WerEnc.dll
-a----      13/8/2025  10:55 a. m.         188000 weretw.dll
-a----      13/8/2025  10:55 a. m.         548768 WerFault.exe
-a----      13/8/2025  10:55 a. m.         175160 WerFaultSecure.exe
-a----      13/8/2025  10:55 a. m.         250240 wermgr.exe
-a----       28/2/2025  8:24 a. m.         196096 werui.dll
-a----      18/5/2025  10:57 a. m.         261424 wevtapi.dll
-a----       28/2/2025  8:24 a. m.          81920 wevtfwd.dll
-a----       28/2/2025  8:23 a. m.         205824 wevtutil.exe
-a----      13/8/2025  10:55 a. m.         142336 wextract.exe
-a----        1/4/2024  3:22 a. m.         115109 WF.msc
-a----       28/2/2025  8:24 a. m.          23040 wfapigp.dll
-a----       28/2/2025  8:24 a. m.          35328 wfdprov.dll
-a----       28/2/2025  8:24 a. m.          69632 WfHC.dll
-a----        1/4/2024  3:22 a. m.          34304 where.exe
-a----       28/2/2025  8:23 a. m.          37752 whhelper.dll
-a----       28/2/2025  8:24 a. m.          64000 whoami.exe
-a----       28/2/2025  8:24 a. m.          84992 wiaacmgr.exe
-a----       28/2/2025  8:24 a. m.         701952 wiaaut.dll
-a----        1/4/2024  3:22 a. m.         166912 wiadefui.dll
-a----        1/4/2024  3:22 a. m.         150528 wiadss.dll
-a----        1/4/2024  3:22 a. m.          90624 wiascanprofiles.dll
-a----       28/2/2025  8:24 a. m.          69120 wiashext.dll
-a----       28/2/2025  8:24 a. m.          15360 wiatrace.dll
-a----      18/5/2025  10:58 a. m.         327168 WiFiDisplay.dll
-a----        1/4/2024  3:22 a. m.           2428 WimBootCompress.ini
-a----      13/8/2025  10:55 a. m.         682880 wimgapi.dll
-a----      13/8/2025  10:55 a. m.         105896 win32u.dll
-a----      13/8/2025  10:55 a. m.         193536 winbio.dll
-a----      17/6/2025  10:27 a. m.          68096 winbioext.dll
-a----      18/5/2025  10:57 a. m.         186576 winbrand.dll
-a----      18/5/2025  10:57 a. m.         319488 wincorlib.dll
-a----      18/5/2025  10:57 a. m.          59904 wincredprovider.dll
-a----        8/7/2025  4:26 p. m.         200704 wincredui.dll
-a----      18/5/2025  10:57 a. m.        1290832 WindowManagementAPI.dll
-a----      18/5/2025  10:57 a. m.         607232 Windows.AccountsControl.dll
-a----        1/4/2024  3:22 a. m.        1045432 Windows.AI.MachineLearning.dll
-a----        1/4/2024  3:22 a. m.          92672 Windows.AI.MachineLearning.Preview.dll
-a----       28/2/2025  8:24 a. m.         107520 Windows.ApplicationModel.Background.SystemEventsBroker.dll
-a----        1/4/2024  3:22 a. m.          30720 Windows.ApplicationModel.Background.TimeBroker.dll
-a----       28/2/2025  8:24 a. m.        1006592 Windows.ApplicationModel.ConversationalAgent.dll
-a----       28/2/2025  8:24 a. m.          30720 windows.applicationmodel.conversationalagent.internal.proxystub.dll
-a----       28/2/2025  8:24 a. m.          51712 windows.applicationmodel.conversationalagent.proxystub.dll
-a----       28/2/2025  8:23 a. m.         142848 Windows.ApplicationModel.Core.dll
-a----        8/7/2025  4:26 p. m.         600240 windows.applicationmodel.datatransfer.dll
-a----      13/8/2025  10:55 a. m.         714336 Windows.ApplicationModel.dll
-a----      18/5/2025  10:57 a. m.         379392 Windows.ApplicationModel.LockScreen.dll
-a----      13/8/2025  10:55 a. m.        1985936 Windows.ApplicationModel.Store.dll
-a----       28/2/2025  8:24 a. m.          44032 Windows.ApplicationModel.Store.Preview.DOSettings.dll
-a----      18/5/2025  10:58 a. m.         246272 Windows.ApplicationModel.Store.TestingFramework.dll
-a----        8/7/2025  4:26 p. m.         395264 Windows.ApplicationModel.Wallet.dll
-a----      13/8/2025  10:55 a. m.        5634560 Windows.Data.Pdf.dll
-a----      18/5/2025  10:57 a. m.          61440 Windows.Devices.Background.dll
-a----       28/2/2025  8:24 a. m.          11776 Windows.Devices.Background.ps.dll
-a----      13/8/2025  10:55 a. m.        1572352 Windows.Devices.Bluetooth.dll
-a----      18/5/2025  10:57 a. m.          79872 Windows.Devices.Custom.dll
-a----       28/2/2025  8:24 a. m.          12288 Windows.Devices.Custom.ps.dll
-a----      17/6/2025  10:26 a. m.         587904 Windows.Devices.Enumeration.dll
-a----        1/4/2024  3:22 a. m.         118784 Windows.Devices.Haptics.dll
-a----      13/8/2025  10:55 a. m.         205824 Windows.Devices.HumanInterfaceDevice.dll
-a----      13/8/2025  10:55 a. m.         488448 Windows.Devices.Lights.dll
-a----      17/6/2025  10:26 a. m.         318464 Windows.Devices.LowLevel.dll
-a----      17/6/2025  10:26 a. m.         316416 Windows.Devices.Midi.dll
-a----      13/8/2025  10:55 a. m.        2132992 Windows.Devices.Perception.dll
-a----      18/5/2025  10:57 a. m.         337408 Windows.Devices.Picker.dll
-a----      17/6/2025  10:26 a. m.        1197056 Windows.Devices.PointOfService.dll
-a----      17/6/2025  10:26 a. m.          53760 Windows.Devices.Portable.dll
-a----       14/3/2025  7:57 p. m.          65536 Windows.Devices.Printers.dll
-a----        1/4/2024  3:22 a. m.          36864 Windows.Devices.Printers.Extensions.dll
-a----       28/2/2025  8:24 a. m.         164352 Windows.Devices.Radios.dll
-a----        1/4/2024  3:22 a. m.         153600 Windows.Devices.Scanners.dll
-a----      13/8/2025  10:55 a. m.        1176120 Windows.Devices.Sensors.dll
-a----      17/6/2025  10:26 a. m.         110080 Windows.Devices.SerialCommunication.dll
-a----      13/8/2025  10:55 a. m.         505856 Windows.Devices.SmartCards.dll
-a----       14/3/2025  7:57 p. m.         389120 Windows.Devices.SmartCards.Phone.dll
-a----      13/8/2025  10:55 a. m.         220672 Windows.Devices.Usb.dll
-a----      18/5/2025  10:57 a. m.         272384 Windows.Devices.WiFi.dll
-a----      17/6/2025  10:26 a. m.         352256 Windows.Devices.WiFiDirect.dll
-a----        8/7/2025  4:26 p. m.         248832 Windows.Energy.dll
-a----      13/8/2025  10:55 a. m.         599040 Windows.FileExplorer.Common.dll
-a----      13/8/2025  10:55 a. m.         642560 Windows.Gaming.Input.dll
-a----      18/5/2025  10:58 a. m.         278528 Windows.Gaming.Preview.dll
-a----        1/4/2024  3:22 a. m.          69632 Windows.Gaming.UI.GameBar.dll
-a----      17/6/2025  10:27 a. m.         274944 Windows.Gaming.XboxLive.Storage.dll
-a----      13/8/2025  10:55 a. m.        1312768 Windows.Globalization.dll
-a----        1/4/2024  3:22 a. m.          50688 Windows.Globalization.Fontgroups.dll
-a----       28/2/2025  8:24 a. m.         678912 Windows.Globalization.PhoneNumberFormatting.dll
-a----      13/8/2025  10:55 a. m.         167872 Windows.Graphics.Display.BrightnessOverride.dll
-a----        8/7/2025  4:26 p. m.         361632 Windows.Graphics.Display.DisplayEnhancementOverride.dll
-a----       28/2/2025  8:24 a. m.         511968 Windows.Graphics.dll
-a----      18/5/2025  10:58 a. m.        1228288 Windows.Graphics.Printing.3D.dll
-a----      13/8/2025  10:55 a. m.         646656 Windows.Graphics.Printing.dll
-a----        8/7/2025  4:26 p. m.          79872 Windows.Graphics.Printing.ProtectedPrint.dll
-a----      13/8/2025  10:55 a. m.        1315840 Windows.Graphics.Printing.Workflow.dll
-a----      13/8/2025  10:55 a. m.          12800 Windows.Graphics.Printing.Workflow.Native.dll
-a----      13/8/2025  10:55 a. m.         467456 Windows.Internal.Devices.Bluetooth.dll
-a----        8/7/2025  4:26 p. m.         258048 Windows.Internal.Devices.Sensors.dll
-a----      13/8/2025  10:55 a. m.         359424 Windows.Internal.Graphics.Display.DisplayColorManagement.dll
-a----        1/4/2024  3:22 a. m.         159232 Windows.Internal.Graphics.Display.DisplayEnhancementManagement.dll
-a----      13/8/2025  10:55 a. m.         959488 Windows.Internal.Management.dll
-a----        1/4/2024  3:22 a. m.          43008 Windows.Internal.SecurityMitigationsBroker.dll
-a----      18/5/2025  10:57 a. m.          67584 windows.internal.shellcommon.AccountsControlExperience.dll
-a----        1/4/2024  3:22 a. m.          57344 windows.internal.shellcommon.AppResolverModal.dll
-a----        1/4/2024  3:22 a. m.          37888 Windows.Internal.ShellCommon.PrintExperience.dll
-a----       28/2/2025  8:23 a. m.          54784 windows.internal.shellcommon.TokenBrokerModal.dll
-a----      13/8/2025  10:55 a. m.         413184 Windows.Internal.UI.Dialogs.dll
-a----      13/8/2025  10:55 a. m.          82432 Windows.Internal.UI.Logon.ProxyStub.dll
-a----      17/6/2025  10:27 a. m.         338944 Windows.Internal.UI.Shell.WindowTabManager.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.Management.EnrollmentStatusTracking.ConfigProvider.dll
-a----      18/5/2025  10:58 a. m.         280064 Windows.Management.InprocObjects.dll
-a----      18/5/2025  10:58 a. m.         106496 Windows.Management.ModernDeployment.ConfigProviders.dll
-a----      18/5/2025  10:58 a. m.        1172992 Windows.Management.Service.dll
-a----      18/5/2025  10:58 a. m.         144304 Windows.Management.Workplace.dll
-a----        1/4/2024  3:22 a. m.          28672 Windows.Management.Workplace.WorkplaceSettings.dll
-a----        8/7/2025  4:26 p. m.         953856 Windows.Media.Audio.dll
-a----      13/8/2025  10:55 a. m.         755712 Windows.Media.BackgroundMediaPlayback.dll
-a----        1/4/2024  3:22 a. m.          15360 Windows.Media.BackgroundPlayback.exe
-a----      13/8/2025  10:55 a. m.         598160 Windows.Media.Devices.dll
-a----      13/8/2025  10:55 a. m.        5270464 Windows.Media.dll
-a----      17/6/2025  10:26 a. m.        1024000 Windows.Media.Editing.dll
-a----        8/7/2025  4:27 p. m.        1235456 Windows.Media.FaceAnalysis.dll
-a----        8/7/2025  4:26 p. m.         506880 Windows.Media.Import.dll
-a----      13/8/2025  10:55 a. m.         485560 Windows.Media.MediaControl.dll
-a----       28/2/2025  8:24 a. m.         701440 Windows.Media.Ocr.dll
-a----      13/8/2025  10:55 a. m.         753664 Windows.Media.Playback.BackgroundMediaPlayer.dll
-a----      13/8/2025  10:55 a. m.         736768 Windows.Media.Playback.MediaPlayer.dll
-a----        1/4/2024  3:22 a. m.          37376 Windows.Media.Playback.ProxyStub.dll
-a----      13/8/2025  10:55 a. m.        8044640 Windows.Media.Protection.PlayReady.dll
-a----      13/8/2025  10:55 a. m.        1332624 Windows.Media.Speech.dll
-a----        8/7/2025  4:26 p. m.         875520 Windows.Media.Streaming.dll
-a----       1/4/2024  12:30 p. m.          79360 Windows.Media.Streaming.ps.dll
-a----      18/5/2025  10:58 a. m.          84480 Windows.Networking.BackgroundTransfer.BackgroundManagerPolicy.dll
-a----      18/5/2025  10:58 a. m.         887296 Windows.Networking.BackgroundTransfer.dll
-a----      13/8/2025  10:55 a. m.         593920 Windows.Networking.Connectivity.dll
-a----      18/5/2025  10:58 a. m.         690176 Windows.Networking.dll
-a----      13/8/2025  10:55 a. m.         142336 Windows.Networking.HostName.dll
-a----       28/2/2025  8:24 a. m.         292352 Windows.Networking.NetworkOperators.ESim.dll
-a----       28/2/2025  8:23 a. m.         115200 Windows.Networking.NetworkOperators.HotspotAuthentication.dll
-a----        1/4/2024  3:22 a. m.         328192 Windows.Networking.Proximity.dll
-a----        1/4/2024  3:22 a. m.          82432 Windows.Networking.ServiceDiscovery.Dnssd.dll
-a----        8/7/2025  4:26 p. m.         109568 Windows.Networking.Sockets.PushEnabledApplication.dll
-a----      13/8/2025  10:55 a. m.         880640 Windows.Networking.Vpn.dll
-a----        1/4/2024  3:22 a. m.          27648 Windows.Networking.XboxLive.ProxyStub.dll
-a----      18/5/2025  10:58 a. m.         376320 Windows.Payments.dll
-a----       28/2/2025  8:24 a. m.         490208 Windows.Perception.Stub.dll
-a----      18/5/2025  10:58 a. m.         181248 Windows.Security.Authentication.Identity.Provider.dll
-a----        8/7/2025  4:26 p. m.         699904 Windows.Security.Authentication.OnlineId.dll
-a----        8/7/2025  4:26 p. m.         970752 Windows.Security.Authentication.Web.Core.dll
-a----       28/2/2025  8:23 a. m.          88896 Windows.Security.Credentials.UI.CredentialPicker.dll
-a----       28/2/2025  8:23 a. m.         111616 Windows.Security.Credentials.UI.UserConsentVerifier.dll
-a----        1/4/2024  3:22 a. m.          84896 Windows.Security.Integrity.dll
-a----      13/8/2025  10:55 a. m.         812928 Windows.Services.TargetedContent.dll
-a----       28/2/2025  8:24 a. m.          96608 Windows.Shell.ServiceHostBuilder.dll
-a----      13/8/2025  10:55 a. m.        4730144 Windows.StateRepository.dll
-a----      13/8/2025  10:55 a. m.         116128 Windows.StateRepositoryBroker.dll
-a----      13/8/2025  10:55 a. m.         250600 Windows.StateRepositoryClient.dll
-a----      13/8/2025  10:55 a. m.          75992 Windows.StateRepositoryCore.dll
-a----      13/8/2025  10:55 a. m.         316632 Windows.StateRepositoryPS.dll
-a----      13/8/2025  10:55 a. m.         339456 Windows.StateRepositoryUpgrade.dll
-a----      13/8/2025  10:55 a. m.         298624 Windows.Storage.ApplicationData.dll
-a----        1/4/2024  3:22 a. m.         144384 Windows.Storage.Compression.dll
-a----      13/8/2025  10:55 a. m.        7225392 windows.storage.dll
-a----        8/7/2025  4:26 p. m.         184448 Windows.Storage.OneCore.dll
-a----      13/8/2025  10:55 a. m.        1040384 Windows.Storage.Search.dll
-a----      17/6/2025  10:27 a. m.         287232 Windows.System.Diagnostics.dll
-a----        1/4/2024  3:22 a. m.          46592 Windows.System.Diagnostics.Telemetry.PlatformTelemetryClient.dll
-a----        1/4/2024  3:22 a. m.          60416 Windows.System.Diagnostics.TraceReporting.PlatformDiagnosticActions.d
                                                  ll
-a----      13/8/2025  10:55 a. m.        1232904 Windows.System.Launcher.dll
-a----      17/6/2025  10:26 a. m.         175696 Windows.System.Profile.HardwareId.dll
-a----      18/5/2025  10:58 a. m.          58368 Windows.System.Profile.PlatformDiagnosticsAndUsageDataSettings.dll
-a----       28/2/2025  8:24 a. m.         134656 Windows.System.Profile.RetailInfo.dll
-a----        1/4/2024  3:22 a. m.          48640 Windows.System.Profile.SystemId.dll
-a----      18/5/2025  10:58 a. m.          44544 Windows.System.Profile.SystemManufacturers.dll
-a----        1/4/2024  3:22 a. m.          17920 Windows.System.RemoteDesktop.dll
-a----      17/6/2025  10:27 a. m.         225792 Windows.System.SystemManagement.dll
-a----        1/4/2024  3:22 a. m.          73728 Windows.System.UserDeviceAssociation.dll
-a----      18/5/2025  10:58 a. m.          70656 Windows.System.UserProfile.DiagnosticsSettings.dll
-a----      13/8/2025  10:54 a. m.         291328 Windows.UI.Accessibility.dll
-a----      13/8/2025  10:55 a. m.        1121280 Windows.UI.Core.TextInput.dll
-a----      13/8/2025  10:55 a. m.        5171200 Windows.UI.Cred.dll
-a----      13/8/2025  10:55 a. m.         334336 Windows.UI.CredDialogController.dll
-a----      13/8/2025  10:55 a. m.        1110488 Windows.UI.dll
-a----      13/8/2025  10:55 a. m.        1232384 Windows.UI.FileExplorer.dll
-a----      13/8/2025  10:55 a. m.        1120256 Windows.UI.Immersive.dll
-a----        1/4/2024  3:22 a. m.        3642368 Windows.UI.Input.Inking.Analysis.dll
-a----      13/8/2025  10:55 a. m.        1435136 Windows.UI.Input.Inking.dll
-a----      18/5/2025  10:58 a. m.         749056 Windows.UI.Search.dll
-a----      17/6/2025  10:27 a. m.        3509760 Windows.UI.Xaml.Controls.dll
-a----      13/8/2025  10:55 a. m.       14861824 Windows.UI.Xaml.dll
-a----       14/3/2025  7:58 p. m.         775680 Windows.UI.Xaml.InkControls.dll
-a----        8/7/2025  4:26 p. m.        1232896 Windows.UI.Xaml.Maps.dll
-a----        8/7/2025  4:26 p. m.         965120 Windows.UI.Xaml.Phone.dll
-a----      13/8/2025  10:55 a. m.         210944 Windows.UI.XamlHost.dll
-a----       28/2/2025  8:24 a. m.          56320 Windows.WARP.JITService.exe
-a----       28/2/2025  8:24 a. m.         161792 Windows.Web.Diagnostics.dll
-a----       28/2/2025  8:23 a. m.         475648 Windows.Web.dll
-a----        8/7/2025  4:26 p. m.         952832 Windows.Web.Http.dll
-a----      13/8/2025  10:55 a. m.        2020616 WindowsCodecs.dll
-a----      13/8/2025  10:55 a. m.         276992 WindowsCodecsExt.dll
-a----      18/5/2025  10:57 a. m.         118784 WindowsDefaultHeatProcessor.dll
-a----      13/8/2025  10:55 a. m.         158080 windowsdefenderapplicationguardcsp.dll
-a----      18/5/2025  10:58 a. m.         227840 windowslivelogin.dll
-a----      18/5/2025  10:58 a. m.          64640 WindowsManagementServiceWinRt.ProxyStub.dll
-a----      18/5/2025  10:57 a. m.         982528 windowsperformancerecordercontrol.dll
-a----      13/8/2025  10:55 a. m.        5027840 windowsudk.shellcommon.dll
-a----      18/5/2025  10:57 a. m.          55296 WinFax.dll
-a----      13/8/2025  10:55 a. m.         895640 winhttp.dll
-a----       28/2/2025  8:24 a. m.          86016 winhttpcom.dll
-a----      13/8/2025  10:55 a. m.        2245320 wininet.dll
-a----       28/2/2025  8:24 a. m.          77072 wininetlui.dll
-a----       14/3/2025  7:58 p. m.          37832 wininitext.dll
-a----       28/2/2025  8:24 a. m.         382464 winipcfile.dll
-a----       28/2/2025  8:24 a. m.         822784 winipcsecproc.dll
-a----        1/4/2024  3:22 a. m.          70656 winipsec.dll
-a----        8/7/2025  4:26 p. m.         157184 Winlangdb.dll
-a----        1/4/2024  3:22 a. m.          35328 winml.dll
-a----      17/6/2025  10:26 a. m.         195864 winmm.dll
-a----      13/8/2025  10:55 a. m.         119384 winmmbase.dll
-a----      17/6/2025  10:26 a. m.        1743360 winmsipc.dll
-a----        1/4/2024  3:22 a. m.          74240 WinMsoIrmProtector.dll
-a----        8/7/2025  4:26 p. m.          20992 winnlsres.dll
-a----      13/8/2025  10:55 a. m.          35208 winnsi.dll
-a----        1/4/2024  3:22 a. m.          70144 WinOpcIrmProtector.dll
-a----        1/4/2024  3:22 a. m.             33 winrm.cmd
-a----        1/4/2024  3:22 a. m.         204072 winrm.vbs
-a----       28/2/2025  8:23 a. m.          46112 winrnr.dll
-a----        1/4/2024  3:22 a. m.          44544 winrs.exe
-a----        1/4/2024  3:22 a. m.         101888 winrscmd.dll
-a----        1/4/2024  3:22 a. m.          25088 winrshost.exe
-a----        1/4/2024  3:22 a. m.           2048 winrsmgr.dll
-a----        1/4/2024  3:22 a. m.           9728 winrssrv.dll
-a----        1/4/2024  3:22 a. m.          17408 WinRTNetMUAHostServer.exe
-a----        1/4/2024  3:22 a. m.         128512 WinRtTracing.dll
-a----      18/5/2025  10:58 a. m.         322560 WinSATAPI.dll
-a----       28/2/2025  8:24 a. m.         210432 WinSCard.dll
-a----        1/4/2024  3:22 a. m.          16384 winshfhc.dll
-a----      13/8/2025  10:55 a. m.         319488 winsku.dll
-a----      13/8/2025  10:55 a. m.         566784 winspool.drv
-a----      18/5/2025  10:58 a. m.         838912 winsqlite3.dll
-a----        1/4/2024  3:22 a. m.          18432 WINSRPC.DLL
-a----      13/8/2025  10:55 a. m.         322856 winsta.dll
-a----        1/4/2024  3:22 a. m.         697344 WinSync.dll
-a----        1/4/2024  3:22 a. m.         191488 WinSyncMetastore.dll
-a----        1/4/2024  3:22 a. m.         114176 WinSyncProviders.dll
-a----      13/8/2025  10:55 a. m.         424624 wintrust.dll
-a----      13/8/2025  10:55 a. m.        1055240 WinTypes.dll
-a----      17/6/2025  10:27 a. m.          87040 WinUICohabitation.dll
-a----        1/4/2024  3:22 a. m.          25600 winusb.dll
-a----        1/4/2024  3:22 a. m.          10240 winver.exe
-a----      13/8/2025  10:55 a. m.         232960 wisp.dll
-a----       28/2/2025  8:24 a. m.          69312 wkscli.dll
-a----        1/4/2024  3:22 a. m.         110080 wkspbrokerAx.dll
-a----        1/4/2024  3:22 a. m.          18432 wksprtPS.dll
-a----      13/8/2025  10:55 a. m.         454040 wlanapi.dll
-a----      13/8/2025  10:55 a. m.         338432 wlancfg.dll
-a----        1/4/2024  3:22 a. m.         191488 wlandlg.dll
-a----      17/6/2025  10:27 a. m.          99328 wlanext.exe
-a----      13/8/2025  10:55 a. m.         332288 wlangpui.dll
-a----       28/2/2025  8:24 a. m.          17920 wlanhlp.dll
-a----        1/4/2024  3:22 a. m.         726528 wlanpref.dll
-a----      17/6/2025  10:27 a. m.         370176 wlanui.dll
-a----        1/4/2024  3:22 a. m.           3072 wlanutil.dll
-a----      13/8/2025  10:55 a. m.         401920 Wldap32.dll
-a----      13/8/2025  10:55 a. m.         370848 wldp.dll
-a----      13/8/2025  10:55 a. m.         133120 wlgpclnt.dll
-a----      18/5/2025  10:58 a. m.         563712 wlidcli.dll
-a----      18/5/2025  10:58 a. m.         242688 wlidcredprov.dll
-a----        1/4/2024  3:22 a. m.         100864 wlidfdp.dll
-a----       28/2/2025  8:23 a. m.          73728 wlidnsp.dll
-a----      17/6/2025  10:27 a. m.         539136 wlidprov.dll
-a----        1/4/2024  3:22 a. m.          30208 wlidres.dll
-a----        8/7/2025  4:26 p. m.         668432 WMADMOD.DLL
-a----        8/7/2025  4:26 p. m.         706576 WMADMOE.DLL
-a----       1/4/2024  12:30 p. m.         263464 WMASF.DLL
-a----      18/5/2025  10:58 a. m.          12288 wmcodecdspps.dll
-a----       1/4/2024  12:30 p. m.          35328 wmdmlog.dll
-a----       1/4/2024  12:30 p. m.          39936 wmdmps.dll
-a----        1/4/2024  3:22 a. m.           5632 wmdrmsdk.dll
-a----      17/6/2025  10:26 a. m.           2560 wmerror.dll
-a----        1/4/2024  3:22 a. m.           5120 wmi.dll
-a----        1/4/2024  3:22 a. m.          41472 wmiclnt.dll
-a----        1/4/2024  3:22 a. m.         138240 wmidcom.dll
-a----      18/5/2025  10:58 a. m.         157696 wmidx.dll
-a----        1/4/2024  3:22 a. m.          24576 wmiprop.dll
-a----        1/4/2024  3:22 a. m.         160768 wmitomi.dll
-a----       28/2/2025  8:24 a. m.        1138688 WMNetMgr.dll
-a----      13/8/2025  10:55 a. m.        9494528 wmp.dll
-a----       28/2/2025  8:24 a. m.         181248 wmpdxm.dll
-a----       28/2/2025  8:24 a. m.         238168 wmpeffects.dll
-a----      17/6/2025  10:26 a. m.         371200 WMPhoto.dll
-a----       28/2/2025  8:24 a. m.           2560 wmploc.DLL
-a----      18/5/2025  10:58 a. m.         120928 wmpps.dll
-a----       31/3/2024  4:23 p. m.         109568 wmpshell.dll
-a----       28/2/2025  8:24 a. m.          16384 wmsgapi.dll
-a----      17/6/2025  10:27 a. m.         866816 WMSPDMOD.DLL
-a----        8/7/2025  4:26 p. m.        1114112 WMSPDMOE.DLL
-a----      17/6/2025  10:26 a. m.        1901816 WMVCORE.DLL
-a----      13/8/2025  10:55 a. m.        2307800 WMVDECOD.DLL
-a----       1/4/2024  12:30 p. m.         188416 wmvdspa.dll
-a----        8/7/2025  4:26 p. m.        2136272 WMVENCOD.DLL
-a----        8/7/2025  4:26 p. m.         291928 WMVSDECD.DLL
-a----        8/7/2025  4:26 p. m.         401920 WMVSENCD.DLL
-a----        8/7/2025  4:26 p. m.         705024 WMVXENCD.DLL
-a----        1/4/2024  3:22 a. m.          29696 WofUtil.dll
-a----        8/7/2025  4:26 p. m.          59904 WordBreakers.dll
-a----      17/6/2025  10:26 a. m.          61952 WorkFoldersRes.dll
-a----      17/6/2025  10:27 a. m.           6144 wow32.dll
-a----       28/2/2025  8:24 a. m.          18432 wowreg32.exe
-a----      13/8/2025  10:55 a. m.        1255936 Wpc.dll
-a----      18/5/2025  10:58 a. m.         653824 WpcWebFilter.dll
-a----      13/8/2025  10:55 a. m.         580608 wpdshext.dll
-a----       28/2/2025  8:24 a. m.          29696 WPDShextAutoplay.exe
-a----       28/2/2025  8:24 a. m.          58880 WPDShServiceObj.dll
-a----       28/2/2025  8:24 a. m.         339968 WPDSp.dll
-a----      13/8/2025  10:55 a. m.        1060864 wpnapps.dll
-a----      13/8/2025  10:55 a. m.         339456 wpnclient.dll
-a----        1/4/2024  3:22 a. m.          11776 WpPortingLibrary.dll
-a----        1/4/2024  3:22 a. m.           4096 ws2help.dll
-a----      13/8/2025  10:55 a. m.         392064 ws2_32.dll
-a----       28/2/2025  8:24 a. m.           8192 wscadminui.exe
-a----      18/5/2025  10:58 a. m.         227848 wscapi.dll
-a----       14/3/2025  7:58 p. m.         180736 wscinterop.dll
-a----       28/2/2025  8:24 a. m.          26112 wscisvif.dll
-a----        1/4/2024  3:22 a. m.          12288 WSClient.dll
-a----       28/2/2025  8:24 a. m.          11264 wscproxystub.dll
-a----      13/8/2025  10:55 a. m.         185344 wscript.exe
-a----       28/2/2025  8:24 a. m.          70656 wscui.cpl
-a----      13/8/2025  10:55 a. m.         627712 WSDApi.dll
-a----      13/8/2025  10:55 a. m.          79360 wsdchngr.dll
-a----        1/4/2024  3:22 a. m.          21504 WsdProviderUtil.dll
-a----      13/8/2025  10:55 a. m.         581120 wsecedit.dll
-a----      18/5/2025  10:57 a. m.          81920 wshbth.dll
-a----       28/2/2025  8:24 a. m.          22016 wshcon.dll
-a----        8/7/2025  4:26 p. m.          16896 wshelper.dll
-a----      13/8/2025  10:55 a. m.          67584 wshext.dll
-a----        1/4/2024  3:22 a. m.          18040 wshhyperv.dll
-a----        1/4/2024  3:22 a. m.          11264 wship6.dll
-a----      13/8/2025  10:55 a. m.         110592 wshom.ocx
-a----        1/4/2024  3:22 a. m.          16384 wshqos.dll
-a----       28/2/2025  8:24 a. m.          15360 wshrm.dll
-a----        1/4/2024  3:22 a. m.          10752 WSHTCPIP.DLL
-a----        1/4/2024  3:22 a. m.          19712 wshunix.dll
-a----      17/6/2025  10:27 a. m.          27136 WsmAgent.dll
-a----        1/4/2024  3:22 a. m.           4675 wsmanconfig_schema.xml
-a----      17/6/2025  10:27 a. m.          37376 WSManHTTPConfig.exe
-a----      17/6/2025  10:27 a. m.          70656 WSManMigrationPlugin.dll
-a----       28/2/2025  8:24 a. m.         147968 WsmAuto.dll
-a----      17/6/2025  10:27 a. m.          10240 wsmplpxy.dll
-a----       28/2/2025  8:24 a. m.          38912 wsmprovhost.exe
-a----        1/4/2024  3:22 a. m.           1559 WsmPty.xsl
-a----      17/6/2025  10:27 a. m.          61952 WsmRes.dll
-a----      17/6/2025  10:27 a. m.        2342400 WsmSvc.dll
-a----        1/4/2024  3:22 a. m.           2426 WsmTxt.xsl
-a----       28/2/2025  8:24 a. m.         242176 WsmWmiPl.dll
-a----        1/4/2024  3:22 a. m.          53760 wsnmp32.dll
-a----        1/4/2024  3:22 a. m.          16384 wsock32.dll
-a----      13/8/2025  10:55 a. m.        1484672 wsp_fs.dll
-a----      13/8/2025  10:55 a. m.        1278848 wsp_health.dll
-a----       28/2/2025  8:24 a. m.         724424 wsp_sr.dll
-a----        1/4/2024  3:22 a. m.          83872 WSTPager.ax
-a----        8/7/2025  4:26 p. m.          51104 wtdccm.dll
-a----        1/4/2024  3:22 a. m.          26544 wtdsensor.dll
-a----      13/8/2025  10:55 a. m.          57912 wtsapi32.dll
-a----      13/8/2025  10:55 a. m.         205200 wuapi.dll
-a----        8/7/2025  4:26 p. m.         275968 wuceffects.dll
-a----        1/4/2024  3:22 a. m.          59904 wudriver.dll
-a----      18/5/2025  10:58 a. m.         119712 wups.dll
-a----      13/8/2025  10:55 a. m.         223744 wusa.exe
-a----      13/8/2025  10:55 a. m.         263592 wusys.dll
-a----       28/2/2025  8:24 a. m.         471552 wvc.dll
-a----      13/8/2025  10:55 a. m.         423936 WwaApi.dll
-a----        1/4/2024  3:22 a. m.          35328 WwaExt.dll
-a----      18/5/2025  10:58 a. m.         910768 WWAHost.exe
-a----       28/2/2025  8:24 a. m.         417368 WWanAPI.dll
-a----      13/8/2025  10:55 a. m.         169984 wwancfg.dll
-a----        1/4/2024  3:22 a. m.           3865 WwanFeatureTests.xml
-a----        1/4/2024  3:22 a. m.          62976 WwanPrfl.dll
-a----        1/4/2024  3:22 a. m.         163688 wwapi.dll
-a----        3/2/2006  8:41 a. m.          14032 x3daudio1_0.dll
-a----       5/3/2007  12:42 p. m.          15128 x3daudio1_1.dll
-a----      22/10/2007  3:37 a. m.          17928 X3DAudio1_2.dll
-a----        5/3/2008  4:00 p. m.          25608 X3DAudio1_3.dll
-a----       30/5/2008  2:17 p. m.          25608 X3DAudio1_4.dll
-a----     27/10/2008  10:04 a. m.          23376 X3DAudio1_5.dll
-a----       16/3/2009  2:18 p. m.          22360 X3DAudio1_6.dll
-a----       4/2/2010  10:01 a. m.          22360 X3DAudio1_7.dll
-a----        3/2/2006  8:42 a. m.         230096 xactengine2_0.dll
-a----      31/3/2006  12:39 p. m.         229584 xactengine2_1.dll
-a----      22/10/2007  3:39 a. m.         267272 xactengine2_10.dll
-a----       31/5/2006  7:24 a. m.         230168 xactengine2_2.dll
-a----       28/7/2006  9:30 a. m.         236824 xactengine2_3.dll
-a----       28/9/2006  4:05 p. m.         237848 xactengine2_4.dll
-a----      8/12/2006  12:02 p. m.         251672 xactengine2_5.dll
-a----       24/1/2007  3:27 p. m.         255848 xactengine2_6.dll
-a----        4/4/2007  6:55 p. m.         261480 xactengine2_7.dll
-a----       20/6/2007  8:46 p. m.         266088 xactengine2_8.dll
-a----      20/7/2007  12:57 a. m.         267112 xactengine2_9.dll
-a----        5/3/2008  4:03 p. m.         238088 xactengine3_0.dll
-a----       30/5/2008  2:18 p. m.         238088 xactengine3_1.dll
-a----      31/7/2008  10:41 a. m.         238088 xactengine3_2.dll
-a----     27/10/2008  10:04 a. m.         235856 xactengine3_3.dll
-a----       16/3/2009  2:18 p. m.         235352 xactengine3_4.dll
-a----        4/9/2009  5:44 p. m.         238936 xactengine3_5.dll
-a----       4/2/2010  10:01 a. m.         238936 xactengine3_6.dll
-a----        2/6/2010  4:55 a. m.         239960 xactengine3_7.dll
-a----       30/5/2008  2:17 p. m.          65032 XAPOFX1_0.dll
-a----      31/7/2008  10:41 a. m.          68616 XAPOFX1_1.dll
-a----     27/10/2008  10:04 a. m.          70992 XAPOFX1_2.dll
-a----        4/9/2009  5:44 p. m.          69464 XAPOFX1_3.dll
-a----       4/2/2010  10:01 a. m.          74072 XAPOFX1_4.dll
-a----        2/6/2010  4:55 a. m.          74072 XAPOFX1_5.dll
-a----        5/3/2008  4:03 p. m.         479752 XAudio2_0.dll
-a----       30/5/2008  2:19 p. m.         507400 XAudio2_1.dll
-a----      31/7/2008  10:40 a. m.         509448 XAudio2_2.dll
-a----     27/10/2008  10:04 a. m.         514384 XAudio2_3.dll
-a----       16/3/2009  2:18 p. m.         517448 XAudio2_4.dll
-a----        4/9/2009  5:44 p. m.         515416 XAudio2_5.dll
-a----       4/2/2010  10:01 a. m.         528216 XAudio2_6.dll
-a----        2/6/2010  4:55 a. m.         527192 XAudio2_7.dll
-a----        1/4/2024  3:22 a. m.           3584 XAudio2_8.dll
-a----        8/7/2025  4:26 p. m.         634880 XAudio2_9.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthManagerProxy.dll
-a----      18/5/2025  10:58 a. m.          75264 XblAuthTokenBrokerExt.dll
-a----      17/6/2025  10:27 a. m.          23552 XblGameSaveProxy.dll
-a----        1/4/2024  3:22 a. m.          73216 xboxgipsynthetic.dll
-a----        1/4/2024  3:22 a. m.          44544 xcopy.exe
-a----      31/3/2006  12:39 p. m.          62672 xinput1_1.dll
-a----       28/7/2006  9:30 a. m.          62744 xinput1_2.dll
-a----        4/4/2007  6:53 p. m.          81768 xinput1_3.dll
-a----        1/4/2024  3:22 a. m.          37888 XInput1_4.dll
-a----        1/4/2024  3:22 a. m.           9216 XInput9_1_0.dll
-a----      13/8/2025  10:55 a. m.          84992 XInputUap.dll
-a----      13/8/2025  10:55 a. m.         106400 xmlfilter.dll
-a----      13/8/2025  10:55 a. m.         231416 xmllite.dll
-a----        1/4/2024  3:22 a. m.          26112 xmlprovi.dll
-a----      13/8/2025  10:55 a. m.         122880 xolehlp.dll
-a----      18/5/2025  10:58 a. m.         295424 XpsDocumentTargetPrint.dll
-a----       14/3/2025  7:57 p. m.         347648 XpsGdiConverter.dll
-a----      13/8/2025  10:55 a. m.        1031680 XpsPrint.dll
-a----       28/2/2025  8:24 a. m.         257536 xpspushlayer.dll
-a----        1/4/2024  3:22 a. m.        1115648 XpsRasterService.dll
-a----      13/8/2025  10:55 a. m.        1928704 xpsservices.dll
-a----      17/6/2025  10:26 a. m.         165888 XpsToPclmConverter.dll
-a----      17/6/2025  10:26 a. m.          76800 XpsToPwgrConverter.dll
-a----      17/6/2025  10:26 a. m.          66048 XpsToTiffConverter.dll
-a----        1/4/2024  3:22 a. m.           4014 xwizard.dtd
-a----       28/2/2025  8:24 a. m.          64512 xwizard.exe
-a----       28/2/2025  8:24 a. m.         384512 xwizards.dll
-a----       28/2/2025  8:24 a. m.         109056 xwreg.dll
-a----       28/2/2025  8:24 a. m.         214016 xwtpdui.dll
-a----       28/2/2025  8:24 a. m.         126464 xwtpw32.dll
-a----       28/2/2025  8:24 a. m.          84480 zipcontainer.dll
-a----      13/8/2025  10:55 a. m.         484864 zipfldr.dll
-a----       28/2/2025  8:24 a. m.          26624 ztrace_maps.dll


PS C:\WINDOWS\system32> require('dotenv').config();
Error en la invocación del método porque [System.String] no contiene ningún método llamado 'config'.
En línea: 1 Carácter: 1
+ require('dotenv').config();
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : MethodNotFound

PS C:\WINDOWS\system32> crequire('dotenv').config();
Error en la invocación del método porque [System.String] no contiene ningún método llamado 'config'.
En línea: 1 Carácter: 1
+ crequire('dotenv').config();
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : MethodNotFound

PS C:\WINDOWS\system32> mkdir banreservas-app


    Directorio: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:38 p. m.                banreservas-app


PS C:\WINDOWS\system32> cd banreservas-app
PS C:\WINDOWS\system32\banreservas-app>
PS C:\WINDOWS\system32\banreservas-app>
PS C:\WINDOWS\system32\banreservas-app> npm init -y

npm error code ENOENT
npm error syscall scandir
npm error path C:\WINDOWS\system32\banreservas-app
npm error errno -4058
npm error enoent ENOENT: no such file or directory, scandir 'C:\WINDOWS\system32\banreservas-app'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: C:\Users\lopez la cabrita\AppData\Local\npm-cache\_logs\2025-09-16T21_38_47_746Z-debug-0.log
PS C:\WINDOWS\system32\banreservas-app>
PS C:\WINDOWS\system32\banreservas-app> mkdir banreservas-app


    Directorio: C:\WINDOWS\system32\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:39 p. m.                banreservas-app


PS C:\WINDOWS\system32\banreservas-app> cd banreservas-app
PS C:\WINDOWS\system32\banreservas-app\banreservas-app> npm init -y

npm error code ENOENT
npm error syscall scandir
npm error path C:\WINDOWS\system32\banreservas-app\banreservas-app
npm error errno -4058
npm error enoent ENOENT: no such file or directory, scandir 'C:\WINDOWS\system32\banreservas-app\banreservas-app'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: C:\Users\lopez la cabrita\AppData\Local\npm-cache\_logs\2025-09-16T21_39_43_772Z-debug-0.log
PS C:\WINDOWS\system32\banreservas-app\banreservas-app> mkdir routes


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> mkdir models


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                models


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch index.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch index.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch .env
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch .env
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch routes/auth.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch routes/auth.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> touch models/User.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch models/User.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app> dir


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                models
d-----       16/9/2025  5:40 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> dir


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                models
d-----       16/9/2025  5:40 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> mkdir banreservas-app


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:40 p. m.                banreservas-app


PS C:\WINDOWS\system32\banreservas-app\banreservas-app> cd banreservas-app
PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> npm init -y

npm error code ENOENT
npm error syscall scandir
npm error path C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app
npm error errno -4058
npm error enoent ENOENT: no such file or directory, scandir 'C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: C:\Users\lopez la cabrita\AppData\Local\npm-cache\_logs\2025-09-16T21_41_08_746Z-debug-0.log
PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> mkdir routes


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:41 p. m.                routes


PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> mkdir models


    Directorio: C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       16/9/2025  5:41 p. m.                models


PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> touch index.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch index.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> touch models/User.js
touch : El término 'touch' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
Compruebe si escribió correctamente el nombre o, si incluyó una ruta de acceso, compruebe que dicha ruta es correcta e
inténtelo de nuevo.
En línea: 1 Carácter: 1
+ touch models/User.js
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (touch:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\banreservas-app\banreservas-app\banreservas-app> app.listen(PORT, () => console.log(`Serv"username": "tuusuario",90,< script  src = "https://unpkg.com/blip-chat-widget@1.11.*"  tipo = "texto/javascript" >
>> < / script >
>> < script >
>>     ( función  ( )  {
>>         ventana . onload  =  función  ( )  {
>>           var  constructor  =  nuevo  BlipChat ( )
>>             . withAppKey ( 'YmxpcHRlc3RjYXJkczoxOGE5NzUwYS1kZjAxLTRhNTgtODA1ZC1kY2ExYmI2NTBmZjk=' )
>>             . withButton ( {
>>               color : '#F00' ,
>>               icono :
>>                  'https://www.google.com.br/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png' ,
>>             } )
>>             . withAuth ( {
>>               tipo de autenticación : BlipChat . DEV_AUTH ,
>>               identidad del usuario : '1234567' ,
>>               contraseña de usuario : 'MTIzNDU2' ,
>>             } )
>>             . withAccount ( {
>>               nombre completo : 'John Doe' ,
>>               correo electrónico : 'johndoe@gmail.com' ,
>>               número de teléfono : '+15055034455' ,
>>               ciudad : 'Decatur' ,
>>             } )
>>             . withEventHandler ( BlipChat . ENTER_EVENT ,  function  ( )  {
>>               console . log ( 'enter' )
>>             } )
>>             . withEventHandler ( BlipChat . LEAVE_EVENT ,  function  ( )  {
>>               console . log ( 'leave' )
>>             } )
>>             . withEventHandler ( BlipChat . LOAD_EVENT ,  function  ( )  {
>>               console . log ( 'chat cargado' )
>>             } )
>>             . withEventHandler ( BlipChat . CREAR_EVENTO_DE_CUENTA , función  ( )  {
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



















































































































































































































































































































































































































































































































































































































































































































































































































































































































































































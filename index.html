<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ဝန်ထမ်းစနစ်</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
    <div id="root"></div>
    <script type="text/babel">
        // [import React, { useState, useEffect } from 'react';
import { Calendar, Clock, Users, DollarSign, Settings, LogOut, Edit, Trash2, Plus, Save, X, AlertCircle, CheckCircle, XCircle } from 'lucide-react';

const AttendanceSystem = () => {
  const [currentUser, setCurrentUser] = useState(null);
  const [employees, setEmployees] = useState([]);
  const [attendance, setAttendance] = useState([]);
  const [customAdjustments, setCustomAdjustments] = useState([]);
  const [users, setUsers] = useState([]);
  const [pendingChanges, setPendingChanges] = useState([]);
  const [payrollSummaries, setPayrollSummaries] = useState([]);
  const [settings, setSettings] = useState({
    workStartTime: '08:00',
    workEndTime: '18:00',
    dataRetentionDays: 35,
    notificationDays: 32
  });
  const [activeTab, setActiveTab] = useState('dashboard');
  const [notifications, setNotifications] = useState([]);

  const EMPLOYEE_TYPES = {
    driver: {
      name: 'ယာဥ်မောင်း',
      baseSalary: 16000,
      otRate: 0.8333,
      lateDeductionRate: 3,
      earlyLeaveDeductionRate: 3
    },
    generalMale: {
      name: 'အထွေထွေဝန်ထမ်း(အမျိုးသား)',
      baseSalary: 12000,
      otRate: 0.8333,
      lateDeductionRate: 3,
      earlyLeaveDeductionRate: 3
    },
    coordinatorFemale: {
      name: 'အထွေထွေစီမံဝန်ထမ်း(အမျိုးသမီး)',
      baseSalary: 10500,
      otRate: 1,
      lateDeductionRate: 3,
      earlyLeaveDeductionRate: 3
    },
    generalFemale: {
      name: 'အထွေထွေဝန်ထမ်း(အမျိုးသမီး)',
      baseSalary: 9000,
      otRate: 0.8333,
      lateDeductionRate: 3,
      earlyLeaveDeductionRate: 3
    }
  };

  const DAYS_MM = ['တနင်္ဂနွေ', 'တနင်္လာ', 'အင်္ဂါ', 'ဗုဒ္ဓဟူး', 'ကြာသပတေး', 'သောကြာ', 'စနေ'];

  const formatDate = (date) => {
    const d = new Date(date);
    const day = String(d.getDate()).padStart(2, '0');
    const month = String(d.getMonth() + 1).padStart(2, '0');
    const year = d.getFullYear();
    return `${day}-${month}-${year}`;
  };

  const getMyanmarDay = (date) => {
    const d = new Date(date);
    return DAYS_MM[d.getDay()];
  };

  const calculateSundayDeduction = (date, hasFullSundayOff, dailySalary) => {
    if (hasFullSundayOff) return 0;
    const d = new Date(date);
    if (d.getDay() !== 0) return 0;
    const weekOfMonth = Math.ceil(d.getDate() / 7);
    if (weekOfMonth === 1 || weekOfMonth === 2) return dailySalary;
    return 0;
  };

  useEffect(() => {
    const loadedEmployees = JSON.parse(localStorage.getItem('employees') || '[]');
    const loadedAttendance = JSON.parse(localStorage.getItem('attendance') || '[]');
    const loadedUsers = JSON.parse(localStorage.getItem('users') || '[]');
    const loadedAdjustments = JSON.parse(localStorage.getItem('customAdjustments') || '[]');
    const loadedSettings = JSON.parse(localStorage.getItem('settings') || JSON.stringify(settings));
    const loadedNotifications = JSON.parse(localStorage.getItem('notifications') || '[]');
    const loadedPendingChanges = JSON.parse(localStorage.getItem('pendingChanges') || '[]');
    const loadedPayrollSummaries = JSON.parse(localStorage.getItem('payrollSummaries') || '[]');

    setEmployees(loadedEmployees);
    setAttendance(loadedAttendance);
    setCustomAdjustments(loadedAdjustments);
    setSettings(loadedSettings);
    setNotifications(loadedNotifications);
    setPendingChanges(loadedPendingChanges);
    setPayrollSummaries(loadedPayrollSummaries);

    if (loadedUsers.length === 0) {
      const defaultAdmin = {
        id: 'admin-1',
        username: 'admin',
        password: 'admin123',
        role: 'admin',
        name: 'System Admin'
      };
      setUsers([defaultAdmin]);
      localStorage.setItem('users', JSON.stringify([defaultAdmin]));
    } else {
      setUsers(loadedUsers);
    }
  }, []);

  useEffect(() => {
    if (employees.length >= 0) localStorage.setItem('employees', JSON.stringify(employees));
  }, [employees]);

  useEffect(() => {
    if (attendance.length >= 0) localStorage.setItem('attendance', JSON.stringify(attendance));
  }, [attendance]);

  useEffect(() => {
    if (users.length > 0) localStorage.setItem('users', JSON.stringify(users));
  }, [users]);

  useEffect(() => {
    if (customAdjustments.length >= 0) localStorage.setItem('customAdjustments', JSON.stringify(customAdjustments));
  }, [customAdjustments]);

  useEffect(() => {
    localStorage.setItem('settings', JSON.stringify(settings));
  }, [settings]);

  useEffect(() => {
    localStorage.setItem('notifications', JSON.stringify(notifications));
  }, [notifications]);

  useEffect(() => {
    if (pendingChanges.length >= 0) localStorage.setItem('pendingChanges', JSON.stringify(pendingChanges));
  }, [pendingChanges]);

  useEffect(() => {
    if (payrollSummaries.length >= 0) localStorage.setItem('payrollSummaries', JSON.stringify(payrollSummaries));
  }, [payrollSummaries]);

  const handleLogin = (username, password) => {
    const user = users.find(u => u.username === username && u.password === password);
    if (user) {
      setCurrentUser(user);
      return true;
    }
    return false;
  };

  const handleLogout = () => {
    setCurrentUser(null);
    setActiveTab('dashboard');
  };

  const addEmployee = (employee) => {
    const employeeType = EMPLOYEE_TYPES[employee.type];
    const newEmployee = {
      ...employee,
      id: `emp-${Date.now()}`,
      baseSalary: employeeType.baseSalary,
      otRate: employeeType.otRate,
      lateDeductionRate: employeeType.lateDeductionRate,
      earlyLeaveDeductionRate: employeeType.earlyLeaveDeductionRate,
      createdAt: new Date().toISOString()
    };
    setEmployees(prev => [...prev, newEmployee]);
  };

  const updateEmployee = (id, updatedData) => {
    if (updatedData.type) {
      const employeeType = EMPLOYEE_TYPES[updatedData.type];
      updatedData.baseSalary = employeeType.baseSalary;
      updatedData.otRate = employeeType.otRate;
      updatedData.lateDeductionRate = employeeType.lateDeductionRate;
      updatedData.earlyLeaveDeductionRate = employeeType.earlyLeaveDeductionRate;
    }
    setEmployees(prev => prev.map(emp => 
      emp.id === id ? { ...emp, ...updatedData } : emp
    ));
  };

  const deleteEmployee = (id) => {
    if (confirm('ဝန်ထမ်းကို ဖျက်ရန် သေချာပါသလား?')) {
      setEmployees(prev => prev.filter(emp => emp.id !== id));
    }
  };

  const checkIn = (employeeId) => {
    const today = new Date().toISOString().split('T')[0];
    const existingRecord = attendance.find(a => 
      a.employeeId === employeeId && a.date === today
    );

    if (existingRecord) {
      alert('ယနေ့အတွက် အလုပ်ဝင်ချိန် မှတ်တမ်းထည့်ပြီးပါပြီ');
      return;
    }

    const now = new Date();
    const checkInTime = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    
    const newRecord = {
      id: `att-${Date.now()}`,
      employeeId,
      date: today,
      checkIn: checkInTime,
      checkOut: null,
      status: 'checked-in',
      calculations: {}
    };

    setAttendance(prev => [...prev, newRecord]);
  };

  const checkOut = (recordId) => {
    const now = new Date();
    const checkOutTime = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    
    setAttendance(prev => prev.map(record => {
      if (record.id === recordId) {
        const employee = employees.find(e => e.id === record.employeeId);
        const calculations = calculatePayroll(record.checkIn, checkOutTime, employee, record.date);
        return {
          ...record,
          checkOut: checkOutTime,
          status: 'completed',
          calculations
        };
      }
      return record;
    }));
  };

  const calculatePayroll = (checkIn, checkOut, employee, date) => {
    const [startHour, startMin] = settings.workStartTime.split(':').map(Number);
    const [endHour, endMin] = settings.workEndTime.split(':').map(Number);
    const [inHour, inMin] = checkIn.split(':').map(Number);
    const [outHour, outMin] = checkOut.split(':').map(Number);

    const workStart = startHour * 60 + startMin;
    const workEnd = endHour * 60 + endMin;
    const actualIn = inHour * 60 + inMin;
    const actualOut = outHour * 60 + outMin;

    let lateMinutes = 0;
    let earlyLeaveMinutes = 0;
    let otMinutes = 0;

    if (actualIn > workStart) lateMinutes = actualIn - workStart;
    if (actualOut < workEnd) earlyLeaveMinutes = workEnd - actualOut;
    if (actualOut > workEnd) otMinutes = actualOut - workEnd;

    const lateDeduction = lateMinutes * employee.lateDeductionRate;
    const earlyLeaveDeduction = earlyLeaveMinutes * employee.earlyLeaveDeductionRate;
    const otPayment = otMinutes * employee.otRate;

    const dailySalary = employee.baseSalary / 30;
    const sundayDeduction = calculateSundayDeduction(date, employee.hasFullSundayOff, dailySalary);

    return {
      lateMinutes,
      earlyLeaveMinutes,
      otMinutes,
      lateDeduction,
      earlyLeaveDeduction,
      otPayment,
      sundayDeduction,
      totalDeduction: lateDeduction + earlyLeaveDeduction + sundayDeduction,
      totalBonus: otPayment
    };
  };

  const addCustomAdjustment = (adjustment) => {
    const newAdjustment = {
      ...adjustment,
      id: `adj-${Date.now()}`,
      createdAt: new Date().toISOString()
    };
    setCustomAdjustments(prev => [...prev, newAdjustment]);
  };

  if (!currentUser) {
    return <LoginScreen onLogin={handleLogin} />;
  }

  if (currentUser.role === 'employee') {
    return <EmployeeView 
      user={currentUser} 
      employees={employees}
      attendance={attendance}
      onCheckIn={checkIn}
      onCheckOut={checkOut}
      onLogout={handleLogout}
      formatDate={formatDate}
      getMyanmarDay={getMyanmarDay}
    />;
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <div className="bg-blue-600 text-white p-4 shadow-lg">
        <div className="max-w-7xl mx-auto flex justify-between items-center">
          <div>
            <h1 className="text-2xl font-bold">ဝန်ထမ်းအလုပ်ချိန် ထိန်းချုပ်စနစ်</h1>
            <p className="text-blue-100 text-sm">{currentUser.name} ({currentUser.role})</p>
          </div>
          <button 
            onClick={handleLogout}
            className="flex items-center gap-2 bg-blue-700 hover:bg-blue-800 px-4 py-2 rounded-lg transition"
          >
            <LogOut size={20} />
            <span>ထွက်မည်</span>
          </button>
        </div>
      </div>

      <div className="bg-white border-b max-w-7xl mx-auto mt-4 rounded-t-lg">
        <div className="flex gap-4 p-2 flex-wrap">
          {['dashboard', 'employees', 'attendance'].map(tab => (
            <button
              key={tab}
              onClick={() => setActiveTab(tab)}
              className={`px-4 py-2 rounded-lg transition ${
                activeTab === tab 
                  ? 'bg-blue-600 text-white' 
                  : 'hover:bg-gray-100'
              }`}
            >
              {tab === 'dashboard' && 'ပင်မစာမျက်နှာ'}
              {tab === 'employees' && 'ဝန်ထမ်းများ'}
              {tab === 'attendance' && 'မှတ်တမ်းများ'}
            </button>
          ))}
        </div>
      </div>

      <div className="max-w-7xl mx-auto bg-white rounded-b-lg shadow-lg p-6 min-h-screen">
        {activeTab === 'dashboard' && (
          <DashboardView 
            employees={employees}
            attendance={attendance}
            formatDate={formatDate}
            getMyanmarDay={getMyanmarDay}
          />
        )}
        {activeTab === 'employees' && (
          <EmployeesManagement
            employees={employees}
            onAdd={addEmployee}
            onUpdate={updateEmployee}
            onDelete={deleteEmployee}
            currentUser={currentUser}
            EMPLOYEE_TYPES={EMPLOYEE_TYPES}
          />
        )}
        {activeTab === 'attendance' && (
          <AttendanceManagement
            employees={employees}
            attendance={attendance}
            setAttendance={setAttendance}
            currentUser={currentUser}
            calculatePayroll={calculatePayroll}
            formatDate={formatDate}
            getMyanmarDay={getMyanmarDay}
          />
        )}
      </div>
    </div>
  );
};

const LoginScreen = ({ onLogin }) => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = () => {
    if (onLogin(username, password)) {
      setError('');
    } else {
      setError('အသုံးပြုသူအမည် သို့မဟုတ် စကားဝှက် မှားယွင်းနေပါသည်');
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-500 to-purple-600 flex items-center justify-center p-4">
      <div className="bg-white rounded-2xl shadow-2xl p-8 w-full max-w-md">
        <div className="text-center mb-8">
          <h1 className="text-3xl font-bold text-gray-800 mb-2">ဝန်ထမ်းစနစ်</h1>
          <p className="text-gray-600">အလုပ်ချိန် ထိန်းချုပ်စနစ်</p>
        </div>
        
        <div className="space-y-4">
          <div>
            <label className="block text-gray-700 mb-2 font-medium">အသုံးပြုသူအမည်</label>
            <input
              type="text"
              value={username}
              onChange={(e) => setUsername(e.target.value)}
              onKeyPress={(e) => e.key === 'Enter' && handleSubmit()}
              className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              placeholder="username"
            />
          </div>
          
          <div>
            <label className="block text-gray-700 mb-2 font-medium">စကားဝှက်</label>
            <input
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              onKeyPress={(e) => e.key === 'Enter' && handleSubmit()}
              className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              placeholder="password"
            />
          </div>

          {error && (
            <div className="bg-red-50 text-red-600 p-3 rounded-lg text-sm">
              {error}
            </div>
          )}

          <button
            onClick={handleSubmit}
            className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 transition font-medium text-lg"
          >
            ဝင်မည်
          </button>
        </div>

        <div className="mt-6 p-4 bg-gray-50 rounded-lg">
          <p className="text-sm text-gray-600 text-center">
            Default Admin: <span className="font-mono">admin / admin123</span>
          </p>
        </div>
      </div>
    </div>
  );
};

const EmployeeView = ({ user, employees, attendance, onCheckIn, onCheckOut, onLogout, formatDate, getMyanmarDay }) => {
  const employee = employees.find(e => e.id === user.employeeId);
  const today = new Date().toISOString().split('T')[0];
  const todayRecord = attendance.find(a => 
    a.employeeId === user.employeeId && a.date === today
  );
  const myAttendance = attendance.filter(a => a.employeeId === user.employeeId);

  return (
    <div className="min-h-screen bg-gray-50">
      <div className="bg-blue-600 text-white p-4 shadow-lg">
        <div className="max-w-4xl mx-auto flex justify-between items-center">
          <div>
            <h1 className="text-2xl font-bold">မင်္ဂလာပါ {employee?.name}</h1>
            <p className="text-blue-100">{employee?.typeName}</p>
          </div>
          <button 
            onClick={onLogout}
            className="flex items-center gap-2 bg-blue-700 hover:bg-blue-800 px-4 py-2 rounded-lg"
          >
            <LogOut size={20} />
            <span>ထွက်မည်</span>
          </button>
        </div>
      </div>

      <div className="max-w-4xl mx-auto p-6 space-y-6">
        <div className="bg-white rounded-xl shadow-lg p-6">
          <h2 className="text-xl font-bold mb-4">ယနေ့ အလုပ်ဝင်/ထွက် - {formatDate(today)} ({getMyanmarDay(today)})</h2>
          {!todayRecord ? (
            <button
              onClick={() => onCheckIn(user.employeeId)}
              className="w-full bg-green-600 text-white py-4 rounded-lg hover:bg-green-700 text-lg font-medium"
            >
              အလုပ်ဝင်ချိန် မှတ်တမ်းတင်မည်
            </button>
          ) : todayRecord.status === 'checked-in' ? (
            <div className="space-y-4">
              <div className="bg-green-50 p-4 rounded-lg">
                <p className="text-green-800">
                  ဝင်ချိန်: <span className="font-bold">{todayRecord.checkIn}</span>
                </p>
              </div>
              <button
                onClick={() => onCheckOut(todayRecord.id)}
                className="w-full bg-orange-600 text-white py-4 rounded-lg hover:bg-orange-700 text-lg font-medium"
              >
                အလုပ်ထွက်ချိန် မှတ်တမ်းတင်မည်
              </button>
            </div>
          ) : (
            <div className="bg-blue-50 p-4 rounded-lg space-y-2">
              <p className="text-blue-800">
                ဝင်ချိန်: <span className="font-bold">{todayRecord.checkIn}</span>
              </p>
              <p className="text-blue-800">
                ထွက်ချိန်: <span className="font-bold">{todayRecord.checkOut}</span>
              </p>
              {todayRecord.calculations && (
                <div className="mt-4 pt-4 border-t border-blue-200 space-y-2">
                  {todayRecord.calculations.lateMinutes > 0 && (
                    <p className="text-red-600 text-sm">
                      နောက်ကျ: {todayRecord.calculations.lateMinutes} မိနစ် 
                      (-{todayRecord.calculations.lateDeduction} ฿)
                    </p>
                  )}
                  {todayRecord.calculations.earlyLeaveMinutes > 0 && (
                    <p className="text-red-600 text-sm">
                      စောပြီးထွက်: {todayRecord.calculations.earlyLeaveMinutes} မိနစ် 
                      (-{todayRecord.calculations.earlyLeaveDeduction} ฿)
                    </p>
                  )}
                  {todayRecord.calculations.sundayDeduction > 0 && (
                    <p className="text-red-600 text-sm">
                      တနင်္ဂနွေ ဖြတ်တောက်: (-{todayRecord.calculations.sundayDeduction.toFixed(2)} ฿)
                    </p>
                  )}
                  {todayRecord.calculations.otMinutes > 0 && (
                    <p className="text-green-600 text-sm">
                      OT: {todayRecord.calculations.otMinutes} မိနစ် 
                      (+{todayRecord.calculations.otPayment.toFixed(2)} ฿)
                    </p>
                  )}
                  <div className="mt-3 pt-3 border-t border-blue-300">
                    <div className="flex justify-between text-sm mb-1">
                      <span className="text-red-600">စုစုပေါင်း ဖြတ်တောက်ငွေ:</span>
                      <span className="text-red-600 font-bold">-{todayRecord.calculations.totalDeduction.toFixed(2)} ฿</span>
                    </div>
                    <div className="flex justify-between text-sm mb-1">
                      <span className="text-green-600">စုစုပေါင်း ရရှိငွေ:</span>
                      <span className="text-green-600 font-bold">+{todayRecord.calculations.totalBonus.toFixed(2)} ฿</span>
                    </div>
                    <div className="flex justify-between text-base font-bold pt-2 border-t border-blue-400">
                      <span className="text-blue-900">အသားတင်ရငွေ:</span>
                      <span className={(todayRecord.calculations.totalBonus - todayRecord.calculations.totalDeduction) >= 0 ? 'text-green-600' : 'text-red-600'}>
                        {(todayRecord.calculations.totalBonus - todayRecord.calculations.totalDeduction).toFixed(2)} ฿
                      </span>
                    </div>
                  </div>
                </div>
              )}
            </div>
          )}
        </div>

        <div className="bg-white rounded-xl shadow-lg p-6">
          <h2 className="text-xl font-bold mb-4">မှတ်တမ်းဟောင်းများ</h2>
          <div className="space-y-2 max-h-96 overflow-y-auto">
            {myAttendance.length === 0 ? (
              <p className="text-center text-gray-500 py-8">မှတ်တမ်း မရှိသေးပါ</p>
            ) : (
              myAttendance.sort((a, b) => new Date(b.date) - new Date(a.date)).map(record => (
                <div key={record.id} className="border rounded-lg p-4 hover:bg-gray-50">
                  <div className="flex justify-between items-start mb-2">
                    <div>
                      <p className="font-semibold">{formatDate(record.date)} ({getMyanmarDay(record.date)})</p>
                      <p className="text-sm text-gray-600">
                        {record.checkIn} - {record.checkOut || 'မထွက်သေး'}
                      </p>
                    </div>
                    <span className={`px-3 py-1 rounded-full text-sm ${
                      record.status === 'completed' ? 'bg-green-100 text-green-700' : 'bg-yellow-100 text-yellow-700'
                    }`}>
                      {record.status === 'completed' ? 'ပြီးစီး' : 'ဆောင်ရွက်ဆဲ'}
                    </span>
                  </div>
                  {record.calculations && record.status === 'completed' && (
                    <div className="mt-2 pt-2 border-t text-sm">
                      <div className="flex justify-between">
                        <span className="text-red-600">ဖြတ်တောက်:</span>
                        <span className="text-red-600 font-bold">-{record.calculations.totalDeduction.toFixed(2)} ฿</span>
                      </div>
                      <div className="flex justify-between">
                        <span className="text-green-600">ရရှိငွေ:</span>
                        <span className="text-green-600 font-bold">+{record.calculations.totalBonus.toFixed(2)} ฿</span>
                      </div>
                      <div className="flex justify-between mt-1 pt-1 border-t font-bold">
                        <span>အသားတင်ရငွေ:</span>
                        <span className={(record.calculations.totalBonus - record.calculations.totalDeduction) >= 0 ? 'text-green-600' : 'text-red-600'}>
                          {(record.calculations.totalBonus - record.calculations.totalDeduction).toFixed(2)} ฿
                        </span>
                      </div>
                    </div>
                  )}
                </div>
              ))
            )}
          </div>
        </div>
      </div>
    </div>
  );
};

const DashboardView = ({ employees, attendance, formatDate, getMyanmarDay }) => {
  const today = new Date().toISOString().split('T')[0];
  const todayAttendance = attendance.filter(a => a.date === today);
  const checkedIn = todayAttendance.filter(a => a.status === 'checked-in').length;
  const completed = todayAttendance.filter(a => a.status === 'completed').length;

  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold">ပင်မစာမျက်နှာ</h2>
      
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        <div className="bg-blue-50 p-6 rounded-xl">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-blue-600 text-sm font-medium">စုစုပေါင်း ဝန်ထမ်း</p>
              <p className="text-3xl font-bold text-blue-700">{employees.length}</p>
            </div>
            <Users className="text-blue-600" size={40} />
          </div>
        </div>

        <div className="bg-green-50 p-6 rounded-xl">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-green-600 text-sm font-medium">ယနေ့ ဝင်ပြီး</p>
              <p className="text-3xl font-bold text-green-700">{checkedIn + completed}</p>
            </div>
            <Clock className="text-green-600" size={40} />
          </div>
        </div>

        <div className="bg-orange-50 p-6 rounded-xl">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-orange-600 text-sm font-medium">ယနေ့ ထွက်ပြီး</p>
              <p className="text-3xl font-bold text-orange-700">{completed}</p>
            </div>
            <Calendar className="text-orange-600" size={40} />
          </div>
        </div>

        <div className="bg-purple-50 p-6 rounded-xl">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-purple-600 text-sm font-medium">စုစုပေါင်း မှတ်တမ်း</p>
              <p className="text-3xl font-bold text-purple-700">{attendance.length}</p>
            </div>
            <DollarSign className="text-purple-600" size={40} />
          </div>
        </div>
      </div>

      <div className="bg-white rounded-xl border p-6">
        <h3 className="text-lg font-bold mb-4">ယနေ့ လုပ်ဆောင်ချက်များ - {formatDate(today)} ({getMyanmarDay(today)})</h3>
        <div className="space-y-2">
          {todayAttendance.length === 0 ? (
            <p className="text-gray-500 text-center py-8">ယနေ့ မှတ်တမ်းမရှိသေးပါ</p>
          ) : (
            todayAttendance.map(record => {
              const employee = employees.find(e => e.id === record.employeeId);
              return (
                <div key={record.id} className="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                  <div>
                    <p className="font-medium">{employee?.name}</p>
                    <p className="text-sm text-gray-600">
                      {record.checkIn} {record.checkOut && `- ${record.checkOut}`}
                    </p>
                  </div>
                  <span className={`px-3 py-1 rounded-full text-sm ${
                    record.status === 'completed' ? 'bg-green-100 text-green-700' : 'bg-yellow-100 text-yellow-700'
                  }`}>
                    {record.status === 'completed' ? 'ပြီးစီး' : 'ဆောင်ရွက်ဆဲ'}
                  </span>
                </div>
              );
            })
          )}
        </div>
      </div>
    </div>
  );
};

const EmployeesManagement = ({ employees, onAdd, onUpdate, onDelete, currentUser, EMPLOYEE_TYPES }) => {
  const [showForm, setShowForm] = useState(false);
  const [editingId, setEditingId] = useState(null);
  const [formData, setFormData] = useState({
    name: '',
    type: 'driver',
    hasFullSundayOff: false,
    phone: '',
    email: ''
  });

  const handleSubmit = () => {
    if (!formData.name || !formData.type) {
      alert('အချက်အလက်များ ပြည့်စုံစွာ ဖြည့်သွင်းပါ');
      return;
    }
    
    const employeeType = EMPLOYEE_TYPES[formData.type];
    const dataToSave = {
      ...formData,
      typeName: employeeType.name
    };
    
    if (editingId) {
      onUpdate(editingId, dataToSave);
      setEditingId(null);
    } else {
      onAdd(dataToSave);
    }
    setFormData({ name: '', type: 'driver', hasFullSundayOff: false, phone: '', email: '' });
    setShowForm(false);
  };

  const handleEdit = (employee) => {
    setFormData({
      name: employee.name,
      type: employee.type,
      hasFullSundayOff: employee.hasFullSundayOff || false,
      phone: employee.phone || '',
      email: employee.email || ''
    });
    setEditingId(employee.id);
    setShowForm(true);
  };

  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold">ဝန်ထမ်းများ စီမံခန့်ခွဲခြင်း</h2>
        {!showForm && (
          <button
            onClick={() => setShowForm(true)}
            className="flex items-center gap-2 bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700"
          >
            <Plus size={20} />
            <span>ဝန်ထမ်းအသစ် ထည့်မည်</span>
          </button>
        )}
      </div>

      {showForm && (
        <div className="bg-blue-50 p-6 rounded-xl border-2 border-blue-200">
          <h3 className="text-lg font-bold mb-4">
            {editingId ? 'ဝန်ထမ်း ပြင်ဆင်ခြင်း' : 'ဝန်ထမ်းအသစ် ထည့်ခြင်း'}
          </h3>
          <div className="grid grid-cols-2 gap-4">
            <div>
              <label className="block text-sm font-medium mb-1">အမည်</label>
              <input
                type="text"
                value={formData.name}
                onChange={(e) => setFormData({...formData, name: e.target.value})}
                className="w-full px-3 py-2 border rounded-lg"
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">ရာထူး</label>
              <select
                value={formData.type}
                onChange={(e) => setFormData({...formData, type: e.target.value})}
                className="w-full px-3 py-2 border rounded-lg"
              >
                {Object.entries(EMPLOYEE_TYPES).map(([key, value]) => (
                  <option key={key} value={key}>{value.name}</option>
                ))}
              </select>
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">ဖုန်းနံပါတ်</label>
              <input
                type="tel"
                value={formData.phone}
                onChange={(e) => setFormData({...formData, phone: e.target.value})}
                className="w-full px-3 py-2 border rounded-lg"
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">အီးမေးလ်</label>
              <input
                type="email"
                value={formData.email}
                onChange={(e) => setFormData({...formData, email: e.target.value})}
                className="w-full px-3 py-2 border rounded-lg"
              />
            </div>
            <div className="col-span-2">
              <label className="flex items-center gap-2">
                <input
                  type="checkbox"
                  checked={formData.hasFullSundayOff}
                  onChange={(e) => setFormData({...formData, hasFullSundayOff: e.target.checked})}
                  className="w-4 h-4"
                />
                <span className="text-sm font-medium">တနင်္ဂနွေတိုင်း နားခွင့်ရှိသည်</span>
              </label>
            </div>
            <div className="col-span-2">
              <div className="bg-gray-100 p-3 rounded text-sm">
                <p><strong>လစာ:</strong> {EMPLOYEE_TYPES[formData.type].baseSalary} ฿</p>
                <p><strong>OT နှုန်း:</strong> {EMPLOYEE_TYPES[formData.type].otRate} ฿/မိနစ်</p>
                <p><strong>နောက်ကျ/စောထွက် ဖြတ်တောက်:</strong> {EMPLOYEE_TYPES[formData.type].lateDeductionRate} ฿/မိနစ်</p>
              </div>
            </div>
            <div className="col-span-2 flex gap-2">
              <button
                onClick={handleSubmit}
                className="flex-1 bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 flex items-center justify-center gap-2"
              >
                <Save size={20} />
                သိမ်းမည်
              </button>
              <button
                onClick={() => {
                  setShowForm(false);
                  setEditingId(null);
                  setFormData({ name: '', type: 'driver', hasFullSundayOff: false, phone: '', email: '' });
                }}
                className="px-6 bg-gray-300 rounded-lg hover:bg-gray-400"
              >
                <X size={20} />
              </button>
            </div>
          </div>
        </div>
      )}

      <div className="grid gap-4">
        {employees.length === 0 ? (
          <p className="text-center text-gray-500 py-8">ဝန်ထမ်း မရှိသေးပါ</p>
        ) : (
          employees.map(employee => (
            <div key={employee.id} className="bg-white border rounded-xl p-4 hover:shadow-lg transition">
              <div className="flex justify-between items-start">
                <div className="flex-1">
                  <h3 className="text-lg font-bold">{employee.name}</h3>
                  <p className="text-gray-600">{employee.typeName}</p>
                  <p className="text-sm text-gray-500 mt-2">
                    လစာ: {employee.baseSalary} ฿ | OT: {employee.otRate} ฿/မိနစ်
                  </p>
                  {employee.hasFullSundayOff && (
                    <span className="inline-block mt-2 px-2 py-1 bg-green-100 text-green-700 text-xs rounded">
                      တနင်္ဂနွေတိုင်း နားခွင့်ရှိသည်
                    </span>
                  )}
                  {employee.phone && (
                    <p className="text-sm text-gray-500 mt-1">ဖုန်း: {employee.phone}</p>
                  )}
                  {employee.email && (
                    <p className="text-sm text-gray-500">အီးမေးလ်: {employee.email}</p>
                  )}
                </div>
                {currentUser.role === 'admin' && (
                  <div className="flex gap-2">
                    <button
                      onClick={() => handleEdit(employee)}
                      className="p-2 text-blue-600 hover:bg-blue-50 rounded-lg"
                    >
                      <Edit size={20} />
                    </button>
                    <button
                      onClick={() => onDelete(employee.id)}
                      className="p-2 text-red-600 hover:bg-red-50 rounded-lg"
                    >
                      <Trash2 size={20} />
                    </button>
                  </div>
                )}
              </div>
            </div>
          ))
        )}
      </div>
    </div>
  );
};

const AttendanceManagement = ({ employees, attendance, setAttendance, currentUser, calculatePayroll, formatDate, getMyanmarDay }) => {
  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold">မှတ်တမ်းများ စီမံခန့်ခွဲခြင်း</h2>

      <div className="space-y-3">
        {attendance.length === 0 ? (
          <p className="text-center text-gray-500 py-8">မှတ်တမ်း မရှိသေးပါ</p>
        ) : (
          attendance.sort((a, b) => new Date(b.date) - new Date(a.date)).map(record => {
            const employee = employees.find(e => e.id === record.employeeId);

            return (
              <div key={record.id} className="bg-white border rounded-xl p-4 hover:shadow-lg transition">
                <div className="flex justify-between items-start">
                  <div className="flex-1">
                    <div className="flex items-center gap-3 mb-2">
                      <h3 className="font-bold">{employee?.name}</h3>
                      <span className="text-sm text-gray-500">{formatDate(record.date)} ({getMyanmarDay(record.date)})</span>
                      <span className={`px-2 py-1 rounded-full text-xs ${
                        record.status === 'completed' ? 'bg-green-100 text-green-700' : 'bg-yellow-100 text-yellow-700'
                      }`}>
                        {record.status === 'completed' ? 'ပြီးစီး' : 'ဆောင်ရွက်ဆဲ'}
                      </span>
                    </div>
                    <p className="text-sm text-gray-600">
                      {record.checkIn} - {record.checkOut || 'မထွက်သေး'}
                    </p>
                    {record.calculations && Object.keys(record.calculations).length > 0 && (
                      <div className="mt-3 pt-3 border-t">
                        <div className="grid grid-cols-3 gap-2 text-sm mb-3">
                          {record.calculations.lateMinutes > 0 && (
                            <div className="text-red-600">
                              <p className="font-medium">နောက်ကျ</p>
                              <p>{record.calculations.lateMinutes} မိနစ်</p>
                              <p className="font-bold">-{record.calculations.lateDeduction} ฿</p>
                            </div>
                          )}
                          {record.calculations.earlyLeaveMinutes > 0 && (
                            <div className="text-orange-600">
                              <p className="font-medium">စောထွက်</p>
                              <p>{record.calculations.earlyLeaveMinutes} မိနစ်</p>
                              <p className="font-bold">-{record.calculations.earlyLeaveDeduction} ฿</p>
                            </div>
                          )}
                          {record.calculations.otMinutes > 0 && (
                            <div className="text-green-600">
                              <p className="font-medium">OT</p>
                              <p>{record.calculations.otMinutes} မိနစ်</p>
                              <p className="font-bold">+{record.calculations.otPayment.toFixed(2)} ฿</p>
                            </div>
                          )}
                          {record.calculations.sundayDeduction > 0 && (
                            <div className="text-red-600">
                              <p className="font-medium">တနင်္ဂနွေ</p>
                              <p className="font-bold">-{record.calculations.sundayDeduction.toFixed(2)} ฿</p>
                            </div>
                          )}
                        </div>
                        <div className="bg-gray-50 p-3 rounded">
                          <div className="flex justify-between text-sm mb-1">
                            <span className="text-red-600">စုစုပေါင်း ဖြတ်တောက်ငွေ:</span>
                            <span className="text-red-600 font-bold">-{record.calculations.totalDeduction.toFixed(2)} ฿</span>
                          </div>
                          <div className="flex justify-between text-sm mb-1">
                            <span className="text-green-600">စုစုပေါင်း ရရှိငွေ:</span>
                            <span className="text-green-600 font-bold">+{record.calculations.totalBonus.toFixed(2)} ฿</span>
                          </div>
                          <div className="flex justify-between text-base font-bold pt-2 border-t border-gray-300">
                            <span>အသားတင်ရငွေ:</span>
                            <span className={(record.calculations.totalBonus - record.calculations.totalDeduction) >= 0 ? 'text-green-600' : 'text-red-600'}>
                              {(record.calculations.totalBonus - record.calculations.totalDeduction).toFixed(2)} ฿
                            </span>
                          </div>
                        </div>
                      </div>
                    )}
                  </div>
                </div>
              </div>
            );
          })
        )}
      </div>
    </div>
  );
};

export default AttendanceSystem;]
    </script>
</body>
</html>

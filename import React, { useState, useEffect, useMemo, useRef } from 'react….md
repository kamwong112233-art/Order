import React, { useState, useEffect, useMemo, useRef } from 'react';  
import { initializeApp } from 'firebase/app';  
import {   
  getAuth,   
  signInAnonymously,   
  signInWithCustomToken,   
  onAuthStateChanged   
} from 'firebase/auth';  
import {   
  getFirestore,   
  collection,   
  addDoc,   
  query,   
  orderBy,   
  onSnapshot,   
  doc,   
  updateDoc,   
  serverTimestamp,  
  writeBatch  
} from 'firebase/firestore';  
import {   
  ChefHat,   
  ClipboardList,   
  Utensils,   
  Trash2,   
  CheckCircle,   
  Clock,   
  ShoppingBag,  
  Users,  
  Wifi,  
  Plus,  
  Minus,  
  X,  
  Banknote,  
  Drumstick,  
  AlertTriangle,  
  BarChart3,  
  Circle,  
  UserCheck  
} from 'lucide-react';  
  
// --- Configuration & Setup ---  
// โปรดตรวจสอบว่าตัวแปร __firebase_config และ __app_id ถูกตั้งค่าใน environment แล้ว  
const firebaseConfig = JSON.parse(__firebase_config);  
const app = initializeApp(firebaseConfig);  
const auth = getAuth(app);  
const db = getFirestore(app);  
const appId = typeof __app_id !== 'undefined' ? __app_id : 'noodle-shop-final-release';  
  
// --- Constants & Data ---  
const TABLES = [1, 2, 3, 4, 5, 6];  
  
const MENU_OPTIONS = {  
  noodles: [  
    { id: 'lek', label: 'เส้นเล็ก' },  
    { id: 'mhee-khao', label: 'หมี่ขาว' },  
    { id: 'mhee-luang-1', label: 'หมี่เหลือง 1 ก้อน' },  
    { id: 'mhee-luang-2', label: 'หมี่เหลือง 2 ก้อน' },  
    { id: 'mama-1', label: 'มาม่า 1 ห่อ' },  
    { id: 'mama-2', label: 'มาม่า 2 ห่อ' },  
    { id: 'yai', label: 'เส้นใหญ่' },  
    { id: 'woon', label: 'วุ้นเส้น' },  
    { id: 'kao-lao', label: 'เกาเหลา' }  
  ],  
  meats: [  
    { id: 'pork', label: 'หมูหมัก' },  
    { id: 'stewed-pork', label: 'หมูเปื่อย' },  
    { id: 'stewed-beef', label: 'เนื้อเปื่อย' },  
    { id: 'mix', label: 'รวม' },  
    { id: 'no-liver', label: 'ไม่ใส่ตับ' },  
    { id: 'none', label: 'ไม่ใส่เนื้อ' }  
  ],  
  meatballs: [  
    { id: 'pork-ball', label: 'ลูกชิ้นหมู' },  
    { id: 'beef-ball', label: 'ลูกชิ้นเนื้อ' },  
    { id: 'no-ball', label: 'ไม่ใส่ลูกชิ้น' }  
  ],  
  soups: [  
    { id: 'nam-tok', label: 'น้ำตก' },  
    { id: 'nam-sai', label: 'น้ำใส' },  
    { id: 'dry', label: 'แห้ง' }  
  ],  
  sizes: [  
    { id: 'regular', label: 'ธรรมดา' },  
    { id: 'special', label: 'พิเศษ' }  
  ],  
  types: [  
    { id: 'dine-in', label: 'ทานที่ร้าน', icon: Users },  
    { id: 'take-away', label: 'กลับบ้าน', icon: ShoppingBag }  
  ]  
};  
  
const VEG_OPTIONS = [  
  { id: 'normal', label: 'ใส่ผักปกติ' },  
  { id: 'no-veg', label: 'ไม่ใส่ผัก' },  
  { id: 'no-bean-sprouts', label: 'ไม่ถั่วงอก' },  
  { id: 'no-garlic', label: 'ไม่เจียว' },  
  { id: 'no-coriander', label: 'ไม่โรย' },  
  { id: 'no-morning-glory', label: 'ไม่ผักบุ้ง' }  
];  
  
// --- Helpers ---  
const getDisplayName = (tableId) => {  
    if (typeof tableId === 'string' && tableId.startsWith('h')) {  
        return `กลับบ้าน ${tableId.substring(1)}`;  
    }  
    return `โต๊ะ ${tableId}`;  
};  
  
const isTakeAwayOrder = (tableId) => {  
    return typeof tableId === 'string' && tableId.startsWith('h');  
};  
  
// --- Main Component ---  
export default function NoodleShopApp() {  
  const [user, setUser] = useState(null);  
  const [view, setView] = useState('waiter');  
  const [orders, setOrders] = useState([]);  
  const [isConnected, setIsConnected] = useState(false);  
  
  useEffect(() => {  
    const initAuth = async () => {  
      try {  
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {  
          await signInWithCustomToken(auth, __initial_auth_token);  
        } else {  
          await signInAnonymously(auth);  
        }  
      } catch (err) {  
        if (!auth.currentUser) await signInAnonymously(auth);  
      }  
    };  
    initAuth();  
    const unsubscribe = onAuthStateChanged(auth, (u) => { setUser(u); if (u) setIsConnected(true); });  
    return () => unsubscribe();  
  }, []);  
  
  useEffect(() => {  
    if (!user) return;  
    // Query all orders sorted by timestamp  
    const q = query(collection(db, 'artifacts', appId, 'users', user.uid, 'orders'), orderBy('timestamp', 'asc'));  
    const unsubscribe = onSnapshot(q, (snapshot) => {  
      const loadedOrders = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));  
      setOrders(loadedOrders);  
    });  
    return () => unsubscribe();  
  }, [user]);  
  
  const addOrdersBatch = async (ordersList) => {  
    if (!user) return;  
    try {  
      const batch = writeBatch(db);  
      ordersList.forEach(orderData => {  
        const docRef = doc(collection(db, 'artifacts', appId, 'users', user.uid, 'orders'));  
        batch.set(docRef, { ...orderData, status: 'pending', timestamp: serverTimestamp() });  
      });  
      await batch.commit();  
    } catch (e) { console.error(e); }  
  };  
  
  const updateOrdersStatusBatch = async (orderIds, newStatus) => {  
    if (!user || !orderIds || orderIds.length === 0) return;  
    try {  
      const batch = writeBatch(db);  
      orderIds.forEach(id => {  
          const orderRef = doc(db, 'artifacts', appId, 'users', user.uid, 'orders', id);  
          batch.update(orderRef, { status: newStatus });  
      });  
      await batch.commit();  
    } catch (e) { console.error(e); }  
  };  
  
  const clearTableOrders = async (tableIdentifier) => {  
    if (!user) return;  
    try {  
      const batch = writeBatch(db);  
      // Convert comparison to String to ensure type matching (Number vs String)  
      const ordersToClear = orders.filter(o =>   
          String(o.table) === String(tableIdentifier) &&   
          o.status === 'served'  
      );  
        
      ordersToClear.forEach(order => {  
        const docRef = doc(db, 'artifacts', appId, 'users', user.uid, 'orders', order.id);  
        batch.update(docRef, { status: 'completed' });   
      });  
  
      await batch.commit();  
    } catch (e) {  
      console.error("Error clearing table:", e);  
    }  
  };  
  
  return (  
    <div className="min-h-screen bg-gray-100 font-sans text-gray-800 pb-20">  
      {/* Navigation */}  
      <div className="bg-orange-600 text-white p-3 shadow-md flex flex-wrap gap-2 justify-between items-center sticky top-0 z-20">  
        <div className="flex items-center gap-2">  
          <Utensils className="h-6 w-6" />  
          <h1 className="text-lg font-bold hidden sm:block">ร้านก๋วยเตี๋ยวรสเด็ด</h1>  
          {!isConnected && <span className="text-xs bg-red-500 px-2 py-1 rounded animate-pulse">เชื่อมต่อ...</span>}  
        </div>  
        <div className="flex bg-orange-700 rounded-lg p-1 overflow-x-auto max-w-full no-scrollbar">  
          <NavButton active={view === 'waiter'} onClick={() => setView('waiter')} icon={<ClipboardList size={16} />} label="รับออเดอร์" />  
          <NavButton active={view === 'kitchen'} onClick={() => setView('kitchen')} icon={<ChefHat size={16} />} label="ครัว" badge={orders.filter(o => o.status === 'pending' || o.status === 'cooking').length} />  
          <NavButton active={view === 'billing'} onClick={() => setView('billing')} icon={<Banknote size={16} />} label="เช็คบิล" badge={orders.filter(o => o.status === 'served').length} />  
          <NavButton active={view === 'stats'} onClick={() => setView('stats')} icon={<BarChart3 size={16} />} label="ยอดขาย" />  
        </div>  
      </div>  
  
      {/* Content */}  
      <div className="p-3 max-w-6xl mx-auto">  
        {!user ? (  
          <div className="flex flex-col items-center justify-center py-20 text-gray-400 space-y-4"><Wifi className="animate-pulse w-12 h-12" /><p>กำลังโหลดข้อมูล...</p></div>  
        ) : view === 'waiter' ? (  
          <WaiterInterface onSubmit={addOrdersBatch} existingOrders={orders} />  
        ) : view === 'kitchen' ? (  
          <KitchenInterface orders={orders} onUpdateStatus={updateOrdersStatusBatch} />  
        ) : view === 'stats' ? (  
          <StatsInterface orders={orders} />  
        ) : (  
          <BillingInterface orders={orders} onClearTable={clearTableOrders} />  
        )}  
      </div>  
    </div>  
  );  
}  
  
function NavButton({ active, onClick, icon, label, badge }) {  
  return (  
    <button onClick={onClick} className={`flex items-center gap-2 px-3 py-1.5 rounded-md transition-all text-sm whitespace-nowrap ${active ? 'bg-white text-orange-700 shadow-sm font-bold' : 'text-orange-100 hover:bg-orange-600'}`}>  
      {icon} {label}  
      {badge > 0 && <span className="ml-1 bg-red-500 text-white text-xs px-1.5 py-0.5 rounded-full">{badge}</span>}  
    </button>  
  );  
}  
  
// --- Waiter Component ---  
function WaiterInterface({ onSubmit, existingOrders }) {  
  const [cart, setCart] = useState([]);  
  const [menuMode, setMenuMode] = useState('noodle');  
  const [quantity, setQuantity] = useState(1);  
  const [selectedTable, setSelectedTable] = useState(null);   
    
  // Check busy tables  
  const busyTables = useMemo(() => {  
      const busy = new Set();  
      existingOrders.forEach(o => {  
          if (o.status !== 'completed' && o.status !== 'cancelled' && typeof o.table === 'number') {  
              busy.add(o.table);  
          }  
      });  
      return busy;  
  }, [existingOrders]);  
  
  // Auto Queue Logic  
  const nextQueueNumber = useMemo(() => {  
      const activeTakeAways = existingOrders.filter(o =>   
          (o.status === 'pending' || o.status === 'cooking' || o.status === 'served') &&  
          typeof o.table === 'string' && o.table.startsWith('h')  
      );  
      const usedNumbers = new Set(activeTakeAways.map(o => parseInt(o.table.substring(1))));  
      let i = 1;  
      while (usedNumbers.has(i)) i++;  
      return i;  
  }, [existingOrders]);  
  
  // Form State (All empty by default, except veg is 'normal' logic handled in component)  
  const [form, setForm] = useState({  
    noodles: [], meats: [], meatballs: [], veg: ['normal'], soup: '', size: '',  
  });  
  
  const toggleSelection = (field, id) => {  
    setForm(prev => {  
      const list = prev[field];  
      return list.includes(id) ? { ...prev, [field]: list.filter(i => i !== id) } : { ...prev, [field]: [...list, id] };  
    });  
  };  
  
  // Auto Meatball Selection Logic  
  const handleMeatToggle = (meatId) => {  
      setForm(prev => {  
          const list = prev.meats;  
          const isAdding = !list.includes(meatId);  
          const newMeats = isAdding ? [...list, meatId] : list.filter(i => i !== meatId);  
          let newMeatballs = prev.meatballs;  
  
          if (isAdding) {  
              if (['pork', 'stewed-pork'].includes(meatId)) {  
                  newMeatballs = ['pork-ball'];   
              } else if (['stewed-beef'].includes(meatId)) {  
                  newMeatballs = ['beef-ball'];   
              }  
          }  
          return { ...prev, meats: newMeats, meatballs: newMeatballs };  
      });  
  };  
  
  const handleVegChange = (vegId) => {  
    let newVegs = [...form.veg];  
    if (vegId === 'no-veg') {  
        newVegs = newVegs.includes('no-veg') ? [] : ['no-veg'];  
    } else if (vegId === 'normal') {  
        newVegs = ['normal'];  
    } else {  
        if (newVegs.includes('no-veg')) newVegs = [];   
        if (newVegs.includes('normal')) newVegs = newVegs.filter(v => v !== 'normal');   
        newVegs = newVegs.includes(vegId) ? newVegs.filter(v => v !== vegId) : [...newVegs, vegId];  
    }  
    setForm({ ...form, veg: newVegs });  
  };  
  
  const handleTableChange = (newTable) => {  
      const newTableId = newTable === 'h' ? `h${nextQueueNumber}` : newTable;  
      if (cart.length > 0 && cart[0].table !== newTableId) {  
          const cartIsTakeAway = typeof cart[0].table === 'string' && cart[0].table.startsWith('h');  
          const newIsTakeAway = newTable === 'h';  
          if (cartIsTakeAway !== newIsTakeAway || (!cartIsTakeAway && cart[0].table !== newTable)) {  
             if(!confirm('เปลี่ยนประเภท/โต๊ะ? รายการในตะกร้าจะถูกล้าง')) return;  
             setCart([]);  
          }  
      }  
      setSelectedTable(newTable);  
  };  
  
  const addToCart = () => {  
      if (!selectedTable) { alert("กรุณาเลือกโต๊ะ หรือ กลับบ้าน"); return; }  
      if (menuMode === 'noodle') {  
          if (form.noodles.length === 0 || form.meats.length === 0 || form.meatballs.length === 0 || !form.soup || !form.size) {  
              alert("กรุณาเลือกรายการให้ครบ (เส้น, เนื้อ, ลูกชิ้น, น้ำ, ขนาด)"); return;  
          }  
      } else if (menuMode === 'rice' && !form.size) {  
          alert("กรุณาเลือกขนาด"); return;  
      }  
  
      const isTakeAway = selectedTable === 'h';  
      const tableId = cart.length > 0 ? cart[0].table : (isTakeAway ? `h${nextQueueNumber}` : selectedTable);  
  
      let orderItem = {  
          id: Date.now(),  
          table: tableId,  
          quantity: quantity,  
          rawForm: { ...form }  
      };  
  
      if (menuMode === 'plain_rice') {  
        orderItem = { ...orderItem, category: 'plain_rice', details: { menu: 'ข้าวเปล่า', size: '-', type: isTakeAway ? 'กลับบ้าน' : 'ทานที่ร้าน' }, summary: 'ข้าวเปล่า' };  
      } else if (menuMode === 'rice') {  
        orderItem = { ...orderItem, category: 'rice', details: { menu: 'ข้าวหมกไก่', size: form.size === 'special' ? 'พิเศษ' : 'ธรรมดา', type: isTakeAway ? 'กลับบ้าน' : 'ทานที่ร้าน', note: form.veg.includes('no-coriander') ? 'ไม่โรย' : '' }, summary: `ข้าวหมกไก่ (${form.size === 'special' ? 'พิเศษ' : 'ธรรมดา'})` };  
      } else {  
        const noodleLabel = form.noodles.map(id => MENU_OPTIONS.noodles.find(n => n.id === id)?.label).join('+');  
        const meatLabel = form.meats.map(id => MENU_OPTIONS.meats.find(m => m.id === id)?.label).join(', ');  
        const ballLabel = form.meatballs.map(id => MENU_OPTIONS.meatballs.find(m => m.id === id)?.label).join(', ');  
        const soupLabel = MENU_OPTIONS.soups.find(s => s.id === form.soup)?.label;  
        orderItem = { ...orderItem, category: 'noodle', details: { noodle: noodleLabel, meat: meatLabel, meatball: ballLabel, veg: form.veg.length > 0 ? form.veg.map(v => VEG_OPTIONS.find(vo => vo.id === v)?.label).join(', ') : 'ไม่ใส่ผัก', soup: soupLabel, size: MENU_OPTIONS.sizes.find(s => s.id === form.size)?.label, type: isTakeAway ? 'กลับบ้าน' : 'ทานที่ร้าน' }, summary: `${noodleLabel} ${soupLabel}` };  
      }  
  
      setCart([...cart, orderItem]);  
      // Reset Form  
      setForm({ noodles: [], meats: [], meatballs: [], veg: ['normal'], soup: '', size: '' });  
      setQuantity(1);   
  };  
  
  const handleSubmitAll = () => {  
      if (cart.length === 0) return;  
      const ordersToSubmit = [];  
      cart.forEach(item => {  
        const { id, quantity, ...orderData } = item;  
        for (let i = 0; i < quantity; i++) ordersToSubmit.push({ ...orderData });  
      });  
      onSubmit(ordersToSubmit);  
      setCart([]);   
      setSelectedTable(null);   
  };  
  
  return (  
    <div className="flex flex-col lg:flex-row gap-6 items-start">  
      <div className="w-full lg:w-2/3 space-y-4 bg-white p-4 rounded-xl shadow-sm">  
          
        {/* Table Selection */}  
        <section>  
          <div className="flex justify-between items-center mb-2">  
              <h3 className="font-bold text-gray-700 text-sm flex items-center"><ClipboardList className="mr-2 w-4 h-4"/> เลือกโต๊ะ / ประเภท</h3>  
              {selectedTable && <span className={`text-xs font-bold px-2 py-1 rounded-full ${selectedTable === 'h' ? 'bg-red-100 text-red-600' : 'bg-orange-100 text-orange-600'}`}>  
                  กำลังสั่ง: {cart.length > 0 ? getDisplayName(cart[0].table) : (selectedTable === 'h' ? `กลับบ้าน (คิวอัตโนมัติ #${nextQueueNumber})` : `โต๊ะ ${selectedTable}`)}  
              </span>}  
          </div>  
          <div className="bg-gray-50 p-3 rounded-lg flex flex-col gap-3">  
             <div className="flex gap-2 overflow-x-auto no-scrollbar pb-1">  
               {TABLES.map(t => {  
                 const isBusy = busyTables.has(t);  
                 return (  
                   <button   
                     key={t}   
                     onClick={() => handleTableChange(t)}  
                     className={`  
                       flex-shrink-0 w-14 h-14 rounded-xl font-bold text-lg border-2 transition-all relative  
                       ${selectedTable === t   
                         ? 'bg-orange-500 text-white border-orange-500 shadow-lg scale-110 z-10'   
                         : isBusy   
                           ? 'bg-red-50 text-red-500 border-red-200 hover:border-red-300'   
                           : 'bg-white text-gray-600 border-gray-200 hover:border-orange-300'  
                       }  
                     `}  
                   >  
                     {t}  
                     {isBusy && (  
                       <span className="absolute -top-2 -right-2 bg-red-500 text-white text-[10px] px-1.5 rounded-full border border-white shadow-sm flex items-center gap-0.5">  
                         <UserCheck size={8}/> ไม่ว่าง  
                       </span>  
                     )}  
                   </button>  
                 );  
               })}  
            </div>  
            <div className="flex items-center gap-3 pt-2 border-t border-gray-200">  
                <button   
                    onClick={() => handleTableChange('h')}  
                    className={`flex-1 px-4 py-3 rounded-lg border-2 font-bold flex items-center justify-center gap-2 transition-all ${selectedTable === 'h' ? 'bg-red-500 text-white border-red-500 shadow-md' : 'bg-white text-red-500 border-red-200 hover:bg-red-50'}`}  
                >  
                    <ShoppingBag size={20} />   
                    <div className="flex flex-col items-start leading-tight">  
                        <span>ซื้อกลับบ้าน</span>  
                        <span className="text-[10px] opacity-80 font-normal">คิวว่างถัดไป: #{nextQueueNumber}</span>  
                    </div>  
                </button>  
            </div>  
          </div>  
        </section>  
  
        {/* Menu Type */}  
        <div className="flex bg-gray-100 p-1 rounded-lg overflow-x-auto">  
          <button onClick={() => setMenuMode('noodle')} className={`flex-1 py-2 px-2 rounded-md font-bold text-sm whitespace-nowrap flex items-center justify-center gap-2 transition-all ${menuMode === 'noodle' ? 'bg-white shadow text-orange-600' : 'text-gray-500'}`}><Utensils size={16}/> ก๋วยเตี๋ยว</button>  
          <button onClick={() => setMenuMode('rice')} className={`flex-1 py-2 px-2 rounded-md font-bold text-sm whitespace-nowrap flex items-center justify-center gap-2 transition-all ${menuMode === 'rice' ? 'bg-white shadow text-yellow-600' : 'text-gray-500'}`}><Drumstick size={16}/> ข้าวหมกไก่</button>  
          <button onClick={() => setMenuMode('plain_rice')} className={`flex-1 py-2 px-2 rounded-md font-bold text-sm whitespace-nowrap flex items-center justify-center gap-2 transition-all ${menuMode === 'plain_rice' ? 'bg-white shadow text-gray-800' : 'text-gray-500'}`}><Circle size={16}/> ข้าวเปล่า</button>  
        </div>  
  
        {menuMode === 'noodle' && (  
          <>  
            <section>  
              <h3 className="font-bold text-gray-700 mb-2 text-sm">เส้น (เลือกผสมได้) <span className="text-red-500">*</span></h3>  
              <div className="grid grid-cols-3 md:grid-cols-4 gap-2">  
                {MENU_OPTIONS.noodles.map(opt => (  
                  <button key={opt.id} onClick={() => toggleSelection('noodles', opt.id)} className={`p-2 rounded-lg border text-sm transition-all relative ${form.noodles.includes(opt.id) ? 'bg-orange-50 border-orange-500 text-orange-700 ring-1 ring-orange-500 font-bold' : 'bg-white border-gray-200 hover:bg-gray-50'}`}>{opt.label}{form.noodles.includes(opt.id) && <CheckCircle size={14} className="absolute top-1 right-1 text-orange-500"/>}</button>  
                ))}  
              </div>  
            </section>  
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">  
              <section>  
                <h3 className="font-bold text-gray-700 mb-2 text-sm">เนื้อสัตว์ <span className="text-red-500">*</span></h3>  
                <div className="grid grid-cols-2 sm:grid-cols-1 gap-1">  
                  {MENU_OPTIONS.meats.map(opt => (  
                    <label key={opt.id} className={`flex items-center p-2 rounded border cursor-pointer transition-all ${form.meats.includes(opt.id) ? 'bg-orange-50 border-orange-400 ring-1 ring-orange-200' : 'bg-white border-gray-200'}`}>  
                        <input type="checkbox" checked={form.meats.includes(opt.id)} onChange={() => handleMeatToggle(opt.id)} className="accent-orange-600 w-4 h-4"/>  
                        <span className="ml-2 text-sm">{opt.label}</span>  
                    </label>  
                  ))}  
                </div>  
              </section>  
              <section>  
                <h3 className="font-bold text-gray-700 mb-2 text-sm">ลูกชิ้น <span className="text-red-500">*</span></h3>  
                <div className="grid grid-cols-2 sm:grid-cols-1 gap-1">  
                  {MENU_OPTIONS.meatballs.map(opt => (  
                    <label key={opt.id} className={`flex items-center p-2 rounded border cursor-pointer transition-all ${form.meatballs.includes(opt.id) ? 'bg-orange-50 border-orange-400 ring-1 ring-orange-200' : 'bg-white border-gray-200'}`}>  
                        <input type="checkbox" checked={form.meatballs.includes(opt.id)} onChange={() => toggleSelection('meatballs', opt.id)} className="accent-orange-600 w-4 h-4"/>  
                        <span className="ml-2 text-sm">{opt.label}</span>  
                    </label>  
                  ))}  
                </div>  
              </section>  
            </div>  
            <div className="grid grid-cols-2 gap-3">  
                <div>  
                    <h3 className="font-bold text-gray-700 mb-2 text-sm">น้ำซุป <span className="text-red-500">*</span></h3>  
                    <div className="flex flex-col gap-1">  
                        {MENU_OPTIONS.soups.map(opt => (<button key={opt.id} onClick={() => setForm({...form, soup: opt.id})} className={`py-2 px-2 rounded border text-center text-sm transition-all ${form.soup === opt.id ? 'bg-blue-50 border-blue-500 text-blue-700 font-bold shadow-sm' : 'bg-white border-gray-200'}`}>{opt.label}</button>))}  
                    </div>  
                </div>  
                <div>  
                    <h3 className="font-bold text-gray-700 mb-2 text-sm">ขนาด <span className="text-red-500">*</span></h3>  
                    <div className="flex flex-col gap-1">  
                        {MENU_OPTIONS.sizes.map(opt => (<button key={opt.id} onClick={() => setForm({...form, size: opt.id})} className={`py-2 px-2 rounded border text-center text-sm transition-all ${form.size === opt.id ? 'bg-purple-50 border-purple-500 text-purple-700 font-bold shadow-sm' : 'bg-white border-gray-200'}`}>{opt.label}</button>))}  
                    </div>  
                </div>  
            </div>  
            <section>  
              <h3 className="font-bold text-gray-700 mb-2 text-sm">ผัก</h3>  
              <div className="flex flex-wrap gap-2">  
                {VEG_OPTIONS.map(opt => (<button key={opt.id} onClick={() => handleVegChange(opt.id)} className={`py-1.5 px-3 rounded-full border text-xs transition-all ${form.veg.includes(opt.id) ? 'bg-green-100 border-green-500 text-green-700 font-bold' : 'bg-white border-gray-200 text-gray-500'}`}>{opt.label}</button>))}  
              </div>  
            </section>  
          </>  
        )}  
          
        {menuMode === 'rice' && (  
          <div className="bg-yellow-50 border border-yellow-200 p-6 rounded-xl flex flex-col items-center justify-center space-y-4">  
             <div className="w-24 h-24 bg-yellow-100 rounded-full flex items-center justify-center text-yellow-600"><Drumstick size={48} /></div>  
             <h3 className="text-xl font-bold text-gray-800">ข้าวหมกไก่</h3>  
             <div className="flex gap-4">  
                 {MENU_OPTIONS.sizes.map(opt => (<button key={opt.id} onClick={() => setForm({...form, size: opt.id})} className={`px-6 py-3 rounded-lg border text-sm transition-all ${form.size === opt.id ? 'bg-yellow-500 text-white shadow-lg scale-105' : 'bg-white border-gray-300'}`}>{opt.label}</button>))}  
             </div>  
             <div className="w-full max-w-xs pt-4"><p className="text-sm font-bold text-gray-600 mb-2">เพิ่มเติม:</p>  
                <div className="flex gap-2"><button onClick={() => toggleSelection('veg', 'no-coriander')} className={`px-3 py-1 rounded text-xs border ${form.veg.includes('no-coriander') ? 'bg-red-100 border-red-500 text-red-700' : 'bg-white'}`}>ไม่โรย</button></div>  
             </div>  
          </div>  
        )}  
  
        {menuMode === 'plain_rice' && <div className="bg-gray-50 border border-gray-200 p-6 rounded-xl flex flex-col items-center justify-center space-y-4 min-h-[300px]"><div className="w-24 h-24 bg-white border border-gray-300 rounded-full flex items-center justify-center text-gray-400"><Circle size={48} /></div><h3 className="text-xl font-bold text-gray-800">ข้าวเปล่า</h3></div>}  
  
        <div className="flex items-center justify-between bg-gray-50 p-4 rounded-xl border border-gray-200">  
            <span className="font-bold text-gray-700">จำนวน:</span>  
            <div className="flex items-center gap-4">  
                <button onClick={() => setQuantity(q => Math.max(1, q - 1))} className="w-10 h-10 rounded-full bg-white border border-gray-300 flex items-center justify-center hover:bg-gray-100"><Minus size={20}/></button>  
                <span className="text-2xl font-bold text-gray-800 w-8 text-center">{quantity}</span>  
                <button onClick={() => setQuantity(q => q + 1)} className="w-10 h-10 rounded-full bg-orange-100 border border-orange-300 flex items-center justify-center hover:bg-orange-200 text-orange-600"><Plus size={20}/></button>  
            </div>  
        </div>  
  
        <div className="block lg:hidden pt-2">  
            <button onClick={addToCart} className="w-full bg-gray-800 text-white py-3 rounded-xl font-bold flex justify-center items-center gap-2 active:scale-95 transition-transform"><Plus size={20}/> เพิ่มลงรายการ</button>  
        </div>  
      </div>  
  
      <div className="w-full lg:w-1/3 bg-white rounded-xl shadow-lg flex flex-col h-auto sticky top-20 border border-gray-100">  
        <div className="p-4 bg-gray-800 text-white rounded-t-xl flex justify-between items-center">  
            <h2 className="font-bold flex items-center gap-2"><ShoppingBag size={20}/> รายการที่รอส่ง</h2>  
            <span className="bg-orange-500 px-2 py-0.5 rounded text-sm font-bold">{cart.reduce((sum, item) => sum + item.quantity, 0)}</span>  
        </div>  
        <div className="p-4 flex-1 min-h-[300px] max-h-[60vh] overflow-y-auto bg-gray-50">  
            {cart.length === 0 ? <div className="h-full flex flex-col items-center justify-center text-gray-400 py-10 opacity-60"><Utensils size={48} className="mb-2"/><p>ไม่มีรายการ</p></div> : (  
                <div className="space-y-3">  
                    {cart.map((item, idx) => (  
                        <div key={item.id} className="bg-white p-3 rounded-lg shadow-sm border border-gray-200 relative">  
                            <button onClick={() => { const n = [...cart]; n.splice(idx, 1); setCart(n); }} className="absolute top-2 right-2 text-gray-300 hover:text-red-500"><X size={16}/></button>  
                            <div className="flex items-center justify-between mb-1 pr-6">  
                                <div className="flex items-center gap-2"><span className="bg-gray-200 text-gray-700 text-xs font-bold px-1.5 rounded">#{idx + 1}</span><span className="font-bold text-gray-800">{item.category === 'rice' ? 'ข้าวหมกไก่' : item.category === 'plain_rice' ? 'ข้าวเปล่า' : item.details.noodle}</span></div>  
                                <span className="bg-orange-100 text-orange-700 text-xs font-bold px-2 py-0.5 rounded-full">x {item.quantity}</span>  
                            </div>  
                            <div className="text-sm text-gray-600 pl-1 space-y-0.5">  
                                {item.category === 'noodle' ? <>{item.details.soup}, {item.details.meat} | {item.details.meatball}<br/><span className="text-xs text-gray-400">{item.details.veg}</span></> : null}  
                                {item.details.size === 'พิเศษ' && <span className="text-purple-600 text-xs font-bold ml-1">★ พิเศษ</span>}  
                            </div>  
                        </div>  
                    ))}  
                </div>  
            )}  
        </div>  
        <div className="p-4 border-t bg-white rounded-b-xl space-y-3">  
            <button onClick={addToCart} className="hidden lg:flex w-full bg-gray-100 hover:bg-gray-200 text-gray-800 py-3 rounded-xl font-bold justify-center items-center gap-2 border border-gray-300"><Plus size={20}/> เพิ่มลงรายการ</button>  
            <button onClick={handleSubmitAll} disabled={cart.length === 0} className="w-full py-4 rounded-xl font-bold text-lg shadow-lg flex items-center justify-center gap-2 bg-orange-600 hover:bg-orange-700 text-white"><CheckCircle size={24} /> ยืนยันสั่งอาหาร</button>  
        </div>  
      </div>  
    </div>  
  );  
}  
  
// --- Kitchen Component ---  
function KitchenInterface({ orders, onUpdateStatus }) {  
  const activeOrders = orders.filter(o => o.status === 'pending' || o.status === 'cooking').sort((a, b) => (a.timestamp?.seconds || 0) - (b.timestamp?.seconds || 0));  
  
  const groupedOrders = useMemo(() => {  
    const groups = [];  
    activeOrders.forEach(order => {  
        let signature = order.category === 'rice' ? `RICE-${order.table}-${order.details.size}-${order.details.note}` : order.category === 'plain_rice' ? `PLAIN-${order.table}` : `NOODLE-${order.table}-${order.details.noodle}-${order.details.soup}-${order.details.meat}-${order.details.meatball}-${order.details.veg}-${order.details.size}`;  
        signature += `-${order.status}`;  
        const existingGroup = groups.find(g => g.signature === signature);  
        if (existingGroup) { existingGroup.count += 1; existingGroup.ids.push(order.id); } else { groups.push({ ...order, signature, count: 1, ids: [order.id] }); }  
    });  
    return groups;  
  }, [activeOrders]);  
  
  return (  
    <div>  
      <div className="flex justify-between items-start mb-4"><h2 className="text-xl font-bold text-gray-700 flex items-center gap-2"><ChefHat className="text-orange-600" /> คิวอาหาร ({activeOrders.length})</h2></div>  
      {groupedOrders.length === 0 ? <div className="text-center py-20 bg-white rounded-xl shadow-sm border border-gray-200 text-gray-400"><Clock className="mx-auto mb-2 w-16 h-16 opacity-20" /><p className="text-lg">ว่างครับเชฟ!</p></div> : <div className="flex flex-col gap-3 mb-8">{groupedOrders.map((group) => <KitchenOrderRow key={group.ids[0]} order={group} onUpdateStatus={onUpdateStatus} />)}</div>}  
    </div>  
  );  
}  
  
function KitchenOrderRow({ order, onUpdateStatus }) {  
  const isCooking = order.status === 'cooking';  
  const isTakeAway = isTakeAwayOrder(order.table);  
  const orderText = order.category === 'rice' ? `ข้าวหมกไก่ ${order.details.size === 'พิเศษ' ? 'พิเศษ' : ''} ${order.details.note}` : order.category === 'plain_rice' ? `ข้าวเปล่า` : [order.details.noodle, order.details.meat !== 'ไม่ใส่เนื้อ' ? order.details.meat : '', order.details.meatball !== 'ไม่ใส่ลูกชิ้น' ? order.details.meatball : '', order.details.soup, order.details.size === 'พิเศษ' ? 'พิเศษ' : '', order.details.veg !== 'ใส่ผักปกติ' ? order.details.veg : ''].filter(p => p && p.trim() !== '').join(' ');  
    
  return (  
    <div className={`rounded-lg overflow-hidden shadow-sm border-l-8 flex flex-col sm:flex-row items-center ${isCooking ? 'border-l-blue-500 bg-blue-50' : 'border-l-orange-500 bg-white'} ${isTakeAway ? 'border-r-4 border-r-red-400' : ''}`}>  
      <div className={`p-3 self-stretch min-w-[100px] flex flex-row sm:flex-col items-center sm:justify-center justify-between border-b sm:border-b-0 sm:border-r border-gray-200 ${isTakeAway ? 'bg-red-50' : 'bg-gray-50'}`}>  
         <div className={`font-black text-xl text-center ${isTakeAway ? 'text-red-600 leading-tight' : 'text-gray-700'}`}>{isTakeAway ? <>กลับบ้าน<br/><span className="text-3xl">{order.table.substring(1)}</span></> : `T${order.table}`}</div>  
      </div>  
      <div className="p-4 flex-1 w-full text-center sm:text-left flex items-center justify-between gap-4">  
         <span className={`text-lg md:text-xl font-bold leading-relaxed ${isCooking ? 'text-blue-900' : 'text-gray-800'}`}>{orderText}</span>  
         <div className="flex-shrink-0"><span className="bg-orange-600 text-white font-black text-2xl px-4 py-2 rounded-lg shadow-sm">x {order.count}</span></div>  
      </div>  
      <div className="p-3 flex items-center justify-end gap-2 min-w-[140px] w-full sm:w-auto border-t sm:border-t-0 sm:border-l border-gray-100">  
          {!isCooking ? <button onClick={() => onUpdateStatus(order.ids, 'cooking')} className="px-4 py-2 bg-blue-100 text-blue-700 rounded-lg font-bold hover:bg-blue-200 w-full sm:w-auto">ทำรายการ</button> : <button onClick={() => onUpdateStatus(order.ids, 'served')} className="px-4 py-2 bg-green-500 text-white rounded-lg font-bold hover:bg-green-600 flex items-center justify-center gap-1 w-full sm:w-auto"><CheckCircle size={16}/> เสร็จ</button>}  
          <button onClick={() => onUpdateStatus(order.ids, 'cancelled')} className="p-2 bg-gray-100 text-gray-400 rounded-lg hover:bg-red-100 hover:text-red-500"><Trash2 size={18} /></button>  
      </div>  
    </div>  
  );  
}  
  
// --- Billing Component ---  
function BillingInterface({ orders, onClearTable }) {  
    const [confirmingTable, setConfirmingTable] = useState(null);  
    const servedOrders = orders.filter(o => o.status === 'served');  
      
    const ordersByTable = servedOrders.reduce((acc, o) => {  
        if (!acc[o.table]) acc[o.table] = [];  
        acc[o.table].push(o);  
        return acc;  
    }, {});  
      
    const tableKeys = Object.keys(ordersByTable).sort((a,b) => {  
        const aIsHome = a.toString().startsWith('h');  
        const bIsHome = b.toString().startsWith('h');  
        if (aIsHome && bIsHome) return parseInt(a.substring(1)) - parseInt(b.substring(1));  
        if (aIsHome) return 1;  
        if (bIsHome) return -1;  
        return parseInt(a) - parseInt(b);  
    });  
  
    const getMeatBadge = (meat) => {  
        if (!meat) return null;  
        if (meat.includes('เนื้อ') || meat.includes('เปื่อย')) return <span className="bg-red-100 text-red-700 border border-red-200 text-xs px-1.5 py-0.5 rounded font-bold ml-1">เนื้อ</span>;  
        if (meat.includes('หมู') || meat.includes('ตับ')) return <span className="bg-pink-100 text-pink-700 border border-pink-200 text-xs px-1.5 py-0.5 rounded font-bold ml-1">หมู</span>;  
        if (meat.includes('ไม่ใส่ตับ')) return <span className="bg-orange-100 text-orange-700 border border-orange-200 text-xs px-1.5 py-0.5 rounded font-bold ml-1">ไม่ตับ</span>;  
        return <span className="bg-orange-100 text-orange-700 border border-orange-200 text-xs px-1.5 py-0.5 rounded font-bold ml-1">{meat}</span>;  
    };  
  
    const getSizeBadge = (size) => {  
        if (size === 'พิเศษ') return <span className="bg-yellow-100 text-yellow-700 border border-yellow-300 text-xs px-1.5 py-0.5 rounded font-bold ml-1">พิเศษ</span>;  
        return <span className="bg-gray-100 text-gray-500 border border-gray-200 text-xs px-1.5 py-0.5 rounded font-normal ml-1">ธรรมดา</span>;  
    };  
  
    // Group items function  
    const groupBillItems = (tableOrders) => {  
        const groups = [];  
        tableOrders.forEach(order => {  
            let key = '';  
            if (order.category === 'rice') key = `R-${order.details.size}-${order.details.note}`;  
            else if (order.category === 'plain_rice') key = `P`;  
            else key = `N-${order.details.noodle}-${order.details.meat}-${order.details.meatball}-${order.details.soup}-${order.details.size}-${order.details.veg}`;  
              
            const existing = groups.find(g => g.key === key);  
            if (existing) {  
                existing.count++;  
            } else {  
                groups.push({ ...order, key, count: 1 });  
            }  
        });  
        return groups.sort((a, b) => {  
            const catOrder = { 'rice': 1, 'noodle': 2, 'plain_rice': 3 };  
            return (catOrder[a.category] || 99) - (catOrder[b.category] || 99);  
        });  
    };  
  
    return (  
        <div>  
            <h2 className="text-xl font-bold text-gray-700 mb-6 flex items-center gap-2"><Banknote className="text-green-600" /> เช็คบิล (รอเก็บเงิน)</h2>  
            {tableKeys.length === 0 ? <div className="text-center py-20 bg-white rounded-xl shadow-sm border border-gray-200 text-gray-400"><p>ยังไม่มีรายการ</p></div> : (  
                <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6">  
                    {tableKeys.map(tableId => {  
                        const isHome = isTakeAwayOrder(tableId);  
                        const groupedItems = groupBillItems(ordersByTable[tableId]);  
                          
                        return (  
                        <div key={tableId} className={`bg-white rounded-xl shadow-md border overflow-hidden flex flex-col ${isHome ? 'border-red-200' : 'border-gray-200'}`}>  
                            <div className={`p-4 flex justify-between items-center ${isHome ? 'bg-red-600 text-white' : 'bg-gray-800 text-white'}`}>  
                                <span className="text-xl font-bold flex items-center gap-2">{isHome ? <><ShoppingBag size={20}/> กลับบ้าน {tableId.substring(1)}</> : `โต๊ะ ${tableId}`}</span>  
                                <span className={`${isHome ? 'bg-red-700' : 'bg-gray-700'} px-2 py-1 rounded text-sm`}>{ordersByTable[tableId].length} ชาม</span>  
                            </div>  
                            <div className={`p-4 flex-1 space-y-2 max-h-[350px] overflow-y-auto ${isHome ? 'bg-red-50' : 'bg-gray-50'}`}>  
                                {groupedItems.map((item, idx) => (  
                                    <div key={idx} className="text-sm flex justify-between items-center border-b border-gray-200 pb-2 last:border-0 bg-white p-2 rounded shadow-sm">  
                                        <div className="flex-1 pr-2">  
                                            <div className="font-bold text-gray-800 flex items-center flex-wrap leading-tight">  
                                                {item.category === 'rice' ? 'ข้าวหมกไก่' : item.category === 'plain_rice' ? 'ข้าวเปล่า' : item.details.noodle}  
                                                {item.category === 'noodle' && getMeatBadge(item.details.meat)}  
                                                {item.category !== 'plain_rice' && getSizeBadge(item.details.size)}  
                                            </div>  
                                            {item.category === 'noodle' && <div className="text-xs text-gray-500 mt-1">{item.details.soup}, {item.details.meatball} {item.details.veg !== 'ไม่ใส่ผัก' && item.details.veg !== 'ใส่ผักปกติ' && `(${item.details.veg})`}</div>}  
                                            {item.category === 'rice' && item.details.note && <div className="text-xs text-red-500 mt-1">{item.details.note}</div>}  
                                        </div>  
                                        <div className="flex-shrink-0"><span className="bg-gray-200 text-gray-700 font-bold px-3 py-1 rounded-full text-sm">x{item.count}</span></div>  
                                    </div>  
                                ))}  
                            </div>  
                            <div className="p-4 bg-white border-t border-gray-100">  
                                {confirmingTable === tableId ? (  
                                    <div className="flex flex-col gap-2 animate-fade-in">  
                                        <div className="text-center text-red-600 text-sm font-bold flex items-center justify-center gap-1"><AlertTriangle size={14}/> ยืนยันจบโต๊ะนี้?</div>  
                                        <div className="flex gap-2"><button onClick={() => { onClearTable(tableId); setConfirmingTable(null); }} className="flex-1 bg-green-600 text-white font-bold py-2 rounded-lg hover:bg-green-700">จ่ายแล้ว</button><button onClick={() => setConfirmingTable(null)} className="flex-1 bg-gray-200 text-gray-700 font-bold py-2 rounded-lg">ยกเลิก</button></div>  
                                    </div>  
                                ) : <button onClick={() => setConfirmingTable(tableId)} className={`w-full font-bold py-3 rounded-lg flex items-center justify-center gap-2 transition-all shadow-sm active:scale-95 ${isHome ? 'bg-red-600 hover:bg-red-700 text-white' : 'bg-green-600 hover:bg-green-700 text-white'}`}><CheckCircle size={20}/> เคลียร์บิล</button>}  
                            </div>  
                        </div>  
                    )})}  
                </div>  
            )}  
        </div>  
    );  
}  
  
// --- Stats Component ---  
function StatsInterface({ orders }) {  
  const stats = orders.filter(o => o.status === 'served' || o.status === 'completed').reduce((acc, o) => {  
      acc.total++;  
      if (o.category === 'rice') acc.rice++; else if (o.category === 'plain_rice') acc.plain_rice++; else if (o.category === 'noodle') { if (o.details.noodle.includes('เกาเหลา')) acc.gaolao++; else acc.noodle++; }  
      return acc;  
  }, { noodle: 0, gaolao: 0, rice: 0, plain_rice: 0, total: 0 });  
  
  return (  
    <div className="space-y-6">  
       <h2 className="text-xl font-bold text-gray-700 flex items-center gap-2"><BarChart3 className="text-orange-600" /> สถิติยอดขายวันนี้</h2>  
       <div className="grid grid-cols-2 md:grid-cols-4 gap-4">  
          <StatCard title="ก๋วยเตี๋ยว" count={stats.noodle} color="orange" icon={<Utensils size={24}/>} />  
          <StatCard title="เกาเหลา" count={stats.gaolao} color="blue" icon={<Utensils size={24}/>} />  
          <StatCard title="ข้าวหมกไก่" count={stats.rice} color="yellow" icon={<Drumstick size={24}/>} />  
          <StatCard title="ข้าวเปล่า" count={stats.plain_rice} color="gray" icon={<Circle size={24}/>} />  
       </div>  
       <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-200 mt-6 text-center"><h3 className="text-gray-500 mb-2">รวมทั้งหมด (ชาม/จาน)</h3><p className="text-5xl font-black text-gray-800">{stats.total}</p></div>  
    </div>  
  );  
}  
  
function StatCard({ title, count, color, icon }) {  
  const colors = { orange: 'bg-orange-50 text-orange-600 border-orange-200', blue: 'bg-blue-50 text-blue-600 border-blue-200', yellow: 'bg-yellow-50 text-yellow-600 border-yellow-200', gray: 'bg-gray-50 text-gray-600 border-gray-200' };  
  return <div className={`p-4 rounded-xl border-2 flex flex-col items-center justify-center space-y-2 ${colors[color]}`}><div className="opacity-80">{icon}</div><div className="font-bold text-gray-600">{title}</div><div className="text-3xl font-black">{count}</div></div>;  
}  
  
  

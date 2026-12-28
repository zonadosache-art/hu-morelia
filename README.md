[file (2).html](https://github.com/user-attachments/files/36907776/file.2.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HU- MORELIA | Comercializadora</title>
  <style>
    :root {
      --gold: #d4af37; --gold-soft: #f0d77d;
      --rasta-green: #1f9d55; --rasta-yellow: #eab308; --rasta-red: #dc2626;
      --bg: #09090b; --surface: rgba(16,16,20,.82); --surface-solid: #141419;
      --text: #f6f4ef; --muted: #b8b3a6; --border: rgba(212,175,55,.28); --ok: #22c55e;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
    html { min-height: 100%; background: var(--bg); }
    body { min-height: 100vh; color: var(--text); overflow-x: clip; }
    [hidden] { display: none !important; }

    .rasta-bar { height: 4px; background: linear-gradient(90deg, var(--rasta-green) 0% 33.3%, var(--rasta-yellow) 33.3% 66.6%, var(--rasta-red) 66.6% 100%); position: sticky; top: 0; z-index: 120; }
    .bg-layer { position: fixed; inset: 0; z-index: -3; background: url('hu-morelia-bg.jpg') center / cover no-repeat; filter: blur(2px) brightness(.45) contrast(1.08); transform: scale(1.04); }
    .bg-vignette { position: fixed; inset: 0; z-index: -2; background:
      radial-gradient(circle at 50% 18%, rgba(212,175,55,.14), transparent 55%),
      radial-gradient(circle at 12% 85%, rgba(31,157,85,.14), transparent 45%),
      radial-gradient(circle at 88% 82%, rgba(220,38,38,.12), transparent 45%),
      linear-gradient(180deg, rgba(9,9,11,.55), rgba(9,9,11,.9)); }
    #smokeCanvas { position: fixed; inset: 0; width: 100%; height: 100%; z-index: 10; pointer-events: none; opacity: .92; mix-blend-mode: screen; }

    header { position: sticky; top: 4px; z-index: 100; backdrop-filter: blur(14px); background: rgba(10,10,13,.84); border-bottom: 1px solid var(--border); padding: .85rem 5%; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: .8rem; }
    .brand { display: flex; align-items: center; gap: .75rem; }
    .brand-mark { width: 44px; height: 44px; border-radius: 11px; border: 1px solid var(--border); object-fit: cover; background: #000; }
    .brand-title { font-family: Georgia, serif; letter-spacing: 2px; font-size: 1.15rem; color: var(--gold-soft); font-weight: 700; }
    .brand-sub { font-size: .68rem; letter-spacing: 3px; color: var(--muted); text-transform: uppercase; }
    nav { display: flex; gap: .45rem; flex-wrap: wrap; align-items: center; }

    button { background: rgba(24,24,30,.92); color: var(--text); border: 1px solid var(--border); padding: .52rem .9rem; border-radius: 9px; cursor: pointer; font-weight: 600; font-size: .88rem; transition: .2s ease; }
    button:hover { border-color: var(--gold); transform: translateY(-1px); }
    button:disabled { opacity: .55; cursor: wait; transform: none; }
    button:focus-visible, a:focus-visible { outline: 2px solid var(--gold-soft); outline-offset: 2px; }
    .btn-gold { background: linear-gradient(135deg, var(--gold), #9e7b1b); color: #09090b; border: none; }
    .btn-rasta { background: linear-gradient(135deg, var(--rasta-green), #156b3a); color: #fff; }
    .btn-ok { background: var(--ok); color: #051312; border: none; }
    .full { width: 100%; }
    .badge { background: var(--rasta-yellow); color: #09090b; padding: .08rem .45rem; border-radius: 999px; font-size: .75rem; margin-left: 4px; font-weight: 800; }

    main { position: relative; z-index: 20; max-width: 1120px; margin: 2.2rem auto 4rem; padding: 0 5%; }
    .view { display: none; }
    .view.active { display: block; animation: fadeIn .25s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

    .hero, .card, .panel { background: var(--surface); backdrop-filter: blur(12px); border: 1px solid var(--border); box-shadow: 0 14px 36px rgba(0,0,0,.42); }
    .hero { border-radius: 20px; padding: 3.1rem 2rem; text-align: center; margin-bottom: 2.2rem; position: relative; overflow: hidden; }
    .hero::after { content: ""; position: absolute; left: 0; right: 0; bottom: 0; height: 3px; background: linear-gradient(90deg, var(--rasta-green), var(--rasta-yellow), var(--rasta-red)); }
    .hero h1 { font-family: Georgia, serif; font-size: clamp(1.9rem, 4vw, 3rem); letter-spacing: 3px; color: var(--gold-soft); }
    .hero p { color: var(--muted); max-width: 650px; margin: 0 auto 1.5rem; }
    .divider { width: 210px; height: 2px; background: linear-gradient(90deg, var(--rasta-green), var(--gold-soft), var(--rasta-red)); margin: .85rem auto 1.1rem; }
    .section-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.1rem; flex-wrap: wrap; gap: .5rem; }
    h2, h3.gold { color: var(--gold-soft); margin-bottom: .6rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(270px, 100%), 1fr)); gap: 1.25rem; }
    .card { border-radius: 16px; padding: 1.5rem; display: flex; flex-direction: column; justify-content: space-between; gap: 1rem; }
    .panel { border-radius: 16px; padding: 1.5rem; max-width: 660px; margin: 0 auto; }
    .price { font-size: 1.35rem; font-weight: 800; color: var(--gold); }
    .muted { color: var(--muted); font-size: .9rem; margin-bottom: .8rem; }
    .row { display: flex; gap: .5rem; align-items: center; flex-wrap: wrap; }
    .center { justify-content: center; }
    hr { border: 0; border-top: 1px solid var(--border); margin: 1.5rem 0; }

    .form-group { margin-bottom: 1rem; }
    label { display: block; color: var(--muted); font-size: .86rem; margin-bottom: .35rem; }
    input, textarea, select { width: 100%; padding: .72rem .85rem; border-radius: 10px; border: 1px solid var(--border); background: var(--surface-solid); color: var(--text); font-size: 1rem; }
    input:focus, textarea:focus, select:focus { outline: none; border-color: var(--gold); }
    .list-row { background: rgba(12,12,16,.86); border: 1px solid var(--border); border-radius: 10px; padding: .8rem 1rem; display: flex; justify-content: space-between; align-items: center; gap: .8rem; margin-bottom: .65rem; overflow-wrap: anywhere; }
    .list-row a { color: var(--gold-soft); }
    .thumb { width: 56px; height: 56px; border-radius: 8px; object-fit: cover; }
    .pill { font-size: .8rem; padding: .25rem .7rem; border-radius: 999px; border: 1px solid var(--border); color: var(--gold-soft); background: rgba(12,12,16,.7); }
    .notice { background: #7f1d1d; color: #fff; padding: .8rem 1rem; border-radius: 10px; margin-bottom: 1rem; }
    .toast { position: fixed; right: 20px; bottom: 20px; z-index: 200; max-width: calc(100vw - 40px); background: var(--gold); color: #09090b; font-weight: 800; padding: .75rem 1.15rem; border-radius: 10px; }
    .toast.error { background: var(--rasta-red); color: #fff; }
  </style>
</head>
<body>
  <div class="rasta-bar"></div>
  <div class="bg-layer" id="bgLayer"></div>
  <div class="bg-vignette"></div>
  <canvas id="smokeCanvas" aria-hidden="true"></canvas>

  <header>
    <div class="brand">
      <img id="brandThumb" class="brand-mark" src="hu-morelia-bg.jpg" alt="" />
      <div>
        <div class="brand-title">HU- MORELIA 🌿</div>
        <div class="brand-sub">Comercializadora</div>
      </div>
    </div>
    <nav>
      <button data-view="home">Inicio</button>
      <button data-view="files">Archivos</button>
      <button data-view="cart">Carrito <span class="badge" id="cartCount">0</span></button>
      <button data-view="account" id="userNavBtn" class="btn-rasta">Cuenta</button>
      <button data-view="admin" class="btn-gold">Admin</button>
    </nav>
  </header>

  <main>
    <div class="notice" id="notice" hidden></div>

    <section id="home" class="view active">
      <div class="hero">
        <h1 id="heroTitle">HU- MORELIA</h1>
        <div class="divider"></div>
        <p id="heroDesc">Comercializadora en Morelia.</p>
        <div class="row center">
          <button class="btn-gold" data-view="cart">Ver mi carrito</button>
          <button class="btn-rasta" data-view="account">Crear cuenta / Entrar</button>
        </div>
      </div>
      <div class="section-head">
        <h2>Catálogo</h2>
        <span class="pill" id="modePill">Modo visitante</span>
      </div>
      <div class="grid" id="productGrid"></div>
    </section>

    <section id="account" class="view">
      <form class="panel" id="authForm">
        <h2 id="authHeading">Iniciar sesión</h2>
        <p class="muted">Usa tu correo para guardar tus pedidos y comprobantes.</p>
        <div class="form-group" id="regNameGroup" hidden>
          <label for="regName">Nombre completo</label>
          <input id="regName" autocomplete="name" maxlength="100" />
        </div>
        <div class="form-group">
          <label for="authEmail">Correo electrónico</label>
          <input type="email" id="authEmail" autocomplete="email" required />
        </div>
        <div class="form-group">
          <label for="authPass">Contraseña</label>
          <input type="password" id="authPass" autocomplete="current-password" minlength="6" required />
        </div>
        <button class="btn-rasta full" id="authSubmitBtn">Entrar</button>
        <button type="button" class="full" id="toggleAuthBtn" style="margin-top:.55rem">¿No tienes cuenta? Regístrate</button>
      </form>

      <div class="panel" id="profileBox" hidden>
        <h2>Tu cuenta</h2>
        <p>Nombre: <strong id="profName"></strong></p>
        <p class="muted" id="profEmail"></p>
        <button data-action="logout">Cerrar sesión</button>
        <hr />
        <h3 class="gold">Tus pedidos</h3>
        <div id="userOrdersList"></div>
      </div>
    </section>

    <section id="cart" class="view">
      <form class="panel" id="checkoutForm">
        <h2>Carrito y pedido</h2>
        <div id="cartItems"></div>
        <h3 style="margin:1rem 0">Total: <span id="cartTotal" class="price"></span></h3>
        <div class="form-group">
          <label for="payMethod">Método de pago</label>
          <select id="payMethod">
            <option>SPEI / Transferencia</option>
            <option>Tarjeta</option>
            <option>Efectivo / Sucursal</option>
          </select>
        </div>
        <div class="form-group">
          <label for="payCustomer">Nombre del comprador / Empresa</label>
          <input id="payCustomer" maxlength="120" required />
        </div>
        <p class="muted">Se registra el pedido, pero no se realiza ningún cobro en línea.</p>
        <button class="btn-ok full">Confirmar pedido</button>
      </form>
    </section>

    <section id="files" class="view">
      <div class="panel">
        <h2>Archivos y comprobantes</h2>
        <p class="muted">Solo tú y el administrador pueden ver tus archivos. JPG, PNG, WebP o PDF, máximo 10 MB.</p>
        <div id="filesGuest"><button class="btn-rasta" data-view="account">Inicia sesión para subir archivos</button></div>
        <div id="filesUser" hidden>
          <div class="form-group">
            <label for="fileInput">Seleccionar archivos</label>
            <input type="file" id="fileInput" multiple accept="image/jpeg,image/png,image/webp,application/pdf" />
          </div>
          <div id="fileList"></div>
        </div>
      </div>
    </section>

    <section id="admin" class="view">
      <form class="panel" id="adminLoginForm">
        <h2>Acceso administrador</h2>
        <p class="muted">Entra con el correo de administrador.</p>
        <div class="form-group">
          <label for="adminEmail">Correo</label>
          <input type="email" id="adminEmail" autocomplete="email" required />
        </div>
        <div class="form-group">
          <label for="adminPass">Contraseña</label>
          <input type="password" id="adminPass" autocomplete="current-password" required />
        </div>
        <button class="btn-gold full">Entrar como admin</button>
      </form>

      <div class="panel" id="adminPanel" hidden>
        <div class="section-head">
          <h2>Panel de administración</h2>
          <button data-action="logout">Cerrar sesión</button>
        </div>

        <form id="brandingForm">
          <div class="form-group">
            <label for="editTitle">Título principal</label>
            <input id="editTitle" maxlength="100" required />
          </div>
          <div class="form-group">
            <label for="editDesc">Descripción</label>
            <textarea id="editDesc" rows="3" maxlength="500"></textarea>
          </div>
          <div class="form-group">
            <label for="bgInput">Imagen de fondo (máximo 5 MB)</label>
            <input type="file" id="bgInput" accept="image/jpeg,image/png,image/webp" />
          </div>
          <button class="btn-gold">Guardar identidad y fondo</button>
        </form>
        <hr />

        <form id="productForm">
          <h3 class="gold">Nuevo producto / servicio</h3>
          <div class="form-group">
            <label for="prodName">Nombre</label>
            <input id="prodName" maxlength="120" required />
          </div>
          <div class="form-group">
            <label for="prodPrice">Precio (MXN)</label>
            <input type="number" id="prodPrice" min="0" step="0.01" required />
          </div>
          <div class="form-group">
            <label for="prodDesc">Descripción</label>
            <input id="prodDesc" maxlength="300" />
          </div>
          <button class="btn-ok">Agregar al catálogo</button>
        </form>
        <hr />

        <h3 class="gold">Todos los pedidos</h3>
        <div id="adminOrdersList"></div>
        <hr />

        <form id="passwordForm">
          <h3 class="gold">Cambiar contraseña</h3>
          <div class="form-group">
            <label for="newPass">Nueva contraseña</label>
            <input type="password" id="newPass" minlength="8" autocomplete="new-password" required />
          </div>
          <button>Actualizar contraseña</button>
        </form>
      </div>
    </section>
  </main>

  <div class="toast" id="toast" role="status" hidden></div>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <script>
    // ====== PEGA AQUÍ TUS DATOS ======
        const SUPABASE_URL = 'https://meyibxialshjzhlwjyzb.supabase.co';
    const SUPABASE_KEY = 'sb_publishable_N6V8FAEx2NjAzeW_aNe5og_aiK_Oheq';

    // =================================

    const CART_KEY = 'hu_morelia_cart_v5';
    const $ = id => document.getElementById(id);
    const configured = !SUPABASE_URL.includes('TU-PROYECTO') && !SUPABASE_KEY.includes('TU_CLAVE');
    const db = configured && window.supabase
      ? window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY)
      : null;

    const state = {
      user: null, isAdmin: false, products: [], orders: [], files: [], cart: loadCart(),
      settings: { title: 'HU- MORELIA', description: 'Comercializadora en Morelia.', bg_url: '' }
    };
    let registerMode = false;
    let sessionVersion = 0;
    let toastTimer;

    // ---------- Utilidades ----------
    const esc = value => String(value ?? '').replace(/[&<>"']/g, c =>
      ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
    const money = n => Number(n).toLocaleString('es-MX', { style: 'currency', currency: 'MXN' });
    const userName = () => state.user?.user_metadata?.name || state.user?.email || '';

    function loadCart() {
      try {
        const saved = JSON.parse(localStorage.getItem(CART_KEY));
        return Array.isArray(saved) ? saved.filter(i => i && i.id && i.qty > 0) : [];
      } catch { return []; }
    }
    function saveCart() {
      try { localStorage.setItem(CART_KEY, JSON.stringify(state.cart)); }
      catch { /* El carrito sigue funcionando hasta cerrar la página */ }
    }
    function toast(message, isError = false) {
      $('toast').textContent = message;
      $('toast').classList.toggle('error', isError);
      $('toast').hidden = false;
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => { $('toast').hidden = true; }, isError ? 6000 : 3000);
    }
    function friendlyError(error) {
      const messages = {
        invalid_credentials: 'Correo o contraseña incorrectos',
        email_not_confirmed: 'Confirma tu correo antes de entrar',
        user_already_exists: 'Ese correo ya está registrado',
        email_address_not_authorized: 'Falta configurar el SMTP para enviar correos',
        over_email_send_rate_limit: 'Se alcanzó el límite de correos; intenta más tarde',
        weak_password: 'La contraseña es demasiado débil'
      };
      return messages[error?.code] || error?.message || 'Ocurrió un error';
    }
    function check(result) {
      if (result.error) throw result.error;
      return result.data;
    }
    async function run(button, task) {
      if (!db) return toast('Falta configurar o cargar Supabase', true);
      if (button) button.disabled = true;
      try { await task(); }
      catch (error) { console.error(error); toast(friendlyError(error), true); }
      finally { if (button) button.disabled = false; }
    }
    function onSubmit(id, task) {
      $(id).addEventListener('submit', event => {
        event.preventDefault();
        run(event.submitter, task);
      });
    }
    function showView(id) {
      document.querySelectorAll('.view').forEach(v => v.classList.toggle('active', v.id === id));
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // ---------- Datos ----------
    async function loadPublic() {
      const [settings, products] = await Promise.all([
        db.from('site_settings').select('*').eq('id', 1).single(),
        db.from('products').select('*').order('id')
      ]);
      state.settings = check(settings);
      state.products = check(products);
      state.cart = state.cart.filter(i => state.products.some(p => p.id === i.id));
      saveCart();
      $('editTitle').value = state.settings.title;
      $('editDesc').value = state.settings.description;
      render();
    }
    async function loadOrders() {
      const data = check(await db.from('orders').select('*').order('created_at', { ascending: false }));
      state.orders = data;
      render();
    }
    async function loadFiles() {
      const rows = check(await db.from('files').select('*').order('created_at', { ascending: false }));
      if (rows.length) {
        const signed = check(await db.storage.from('comprobantes')
          .createSignedUrls(rows.map(f => f.path), 3600));
        const urls = new Map(signed.map(s => [s.path, s.signedUrl]));
        rows.forEach(f => { f.url = urls.get(f.path) || ''; });
      }
      state.files = rows;
      render();
    }
    async function handleSession(session) {
      const nextUser = session?.user || null;
      if (nextUser && nextUser.id === state.user?.id) {
        state.user = nextUser;
        return render();
      }
      const version = ++sessionVersion;
      Object.assign(state, { user: nextUser, isAdmin: false, orders: [], files: [] });
      $('payCustomer').value = nextUser ? userName() : '';
      render();
      if (!nextUser) return;
      const isAdmin = check(await db.rpc('is_admin'));
      if (version !== sessionVersion) return;
      state.isAdmin = isAdmin;
      render();
      await Promise.all([loadOrders(), loadFiles()]);
    }

    // ---------- Pantalla ----------
    function orderRows(orders, showCustomer) {
      if (!orders.length) return '<p class="muted">Aún no hay pedidos.</p>';
      return orders.map(o => `
        <div class="list-row">
          <div>
            <strong>#${o.id} · ${esc(new Date(o.created_at).toLocaleDateString('es-MX'))}</strong><br />
            <small>${esc(o.method)}${showCustomer ? ` · ${esc(o.customer)} · ${esc(o.user_email)}` : ''}</small><br />
            <small>${o.items.map(i => `${Number(i.qty)} × ${esc(i.name)}`).join(', ')}</small>
          </div>
          <strong>${money(o.total)}</strong>
        </div>`).join('');
    }
    function render() {
      const { user, isAdmin, settings } = state;
      $('heroTitle').textContent = settings.title;
      $('heroDesc').textContent = settings.description;
      const bg = settings.bg_url || 'hu-morelia-bg.jpg';
      $('bgLayer').style.backgroundImage = `url(${JSON.stringify(bg)})`;
      if ($('brandThumb').getAttribute('src') !== bg) $('brandThumb').src = bg;

      $('modePill').textContent = isAdmin ? 'Modo admin activo' : user ? 'Sesión iniciada' : 'Modo visitante';
      $('userNavBtn').textContent = user ? `👤 ${userName().split(' ')[0]}` : 'Cuenta';
      $('authForm').hidden = !!user;
      $('profileBox').hidden = !user;
      $('profName').textContent = userName();
      $('profEmail').textContent = user?.email || '';
      $('userOrdersList').innerHTML = orderRows(state.orders.filter(o => o.user_id === user?.id), false);

      $('adminLoginForm').hidden = isAdmin;
      $('adminPanel').hidden = !isAdmin;
      $('adminOrdersList').innerHTML = isAdmin ? orderRows(state.orders, true) : '';

      $('productGrid').innerHTML = state.products.map(p => `
        <article class="card">
          <div><h3>${esc(p.name)}</h3><p class="muted">${esc(p.description)}</p></div>
          <div>
            <div class="price">${money(p.price)}</div>
            <div class="row" style="margin-top:.75rem">
              <button class="btn-gold" style="flex:1" data-action="add" data-id="${p.id}">Agregar</button>
              ${isAdmin ? `<button data-action="delete-product" data-id="${p.id}">Borrar</button>` : ''}
            </div>
          </div>
        </article>`).join('') || '<p class="muted">No hay productos para mostrar.</p>';

      let total = 0;
      $('cartCount').textContent = state.cart.reduce((sum, i) => sum + i.qty, 0);
      $('cartItems').innerHTML = state.cart.map(item => {
        const p = state.products.find(x => x.id === item.id);
        if (!p) return '';
        total += Number(p.price) * item.qty;
        return `<div class="list-row">
          <span>${esc(p.name)}<br /><strong>${money(p.price * item.qty)}</strong></span>
          <span class="row">
            <button type="button" data-action="less" data-id="${p.id}" aria-label="Quitar uno">−</button>
            ${item.qty}
            <button type="button" data-action="add" data-id="${p.id}" aria-label="Agregar uno">+</button>
          </span>
        </div>`;
      }).join('') || '<p class="muted">Carrito vacío.</p>';
      $('cartTotal').textContent = money(total);

      $('filesGuest').hidden = !!user;
      $('filesUser').hidden = !user;
      $('fileList').innerHTML = state.files.map(f => `
        <div class="list-row">
          <div class="row">
            ${f.type.startsWith('image/') && f.url ? `<img class="thumb" src="${esc(f.url)}" alt="" />` : '📄'}
            <div>
              ${f.url ? `<a href="${esc(f.url)}" target="_blank" rel="noopener">${esc(f.name)}</a>` : esc(f.name)}<br />
              <small>${(f.size / 1024).toFixed(1)} KB${isAdmin ? ` · ${esc(f.user_email)}` : ''}</small>
            </div>
          </div>
          ${isAdmin ? `<button data-action="delete-file" data-id="${f.id}">Eliminar</button>` : ''}
        </div>`).join('') || '<p class="muted">Sin archivos todavía.</p>';
    }

    // ---------- Cuentas ----------
    $('toggleAuthBtn').addEventListener('click', () => {
      registerMode = !registerMode;
      $('regNameGroup').hidden = !registerMode;
      $('regName').required = registerMode;
      $('authPass').autocomplete = registerMode ? 'new-password' : 'current-password';
      $('authHeading').textContent = registerMode ? 'Crear cuenta' : 'Iniciar sesión';
      $('authSubmitBtn').textContent = registerMode ? 'Registrarme' : 'Entrar';
      $('toggleAuthBtn').textContent = registerMode ? '¿Ya tienes cuenta? Inicia sesión' : '¿No tienes cuenta? Regístrate';
    });

    onSubmit('authForm', async () => {
      const email = $('authEmail').value.trim().toLowerCase();
      const password = $('authPass').value;
      if (registerMode) {
        const name = $('regName').value.trim();
        if (!name) return toast('Ingresa tu nombre', true);
        const data = check(await db.auth.signUp({ email, password, options: { data: { name } } }));
        toast(data.session ? 'Cuenta creada' : 'Revisa tu correo para continuar. Si ya tenías cuenta, inicia sesión.');
      } else {
        check(await db.auth.signInWithPassword({ email, password }));
        toast('Bienvenido');
      }
      $('authPass').value = '';
    });

    onSubmit('adminLoginForm', async () => {
      check(await db.auth.signInWithPassword({
        email: $('adminEmail').value.trim().toLowerCase(),
        password: $('adminPass').value
      }));
      $('adminPass').value = '';
      const isAdmin = check(await db.rpc('is_admin'));
      toast(isAdmin ? 'Sesión de admin iniciada' : 'Entraste, pero esta cuenta no es administradora', !isAdmin);
    });

    onSubmit('passwordForm', async () => {
      check(await db.auth.updateUser({ password: $('newPass').value }));
      $('newPass').value = '';
      toast('Contraseña actualizada');
    });

    // ---------- Administración ----------
    onSubmit('brandingForm', async () => {
      let bg_url = state.settings.bg_url;
      const file = $('bgInput').files[0];
      if (file) {
        if (file.size > 5 * 1024 * 1024) return toast('La imagen supera 5 MB', true);
        const path = `fondo-${Date.now()}`;
        check(await db.storage.from('sitio').upload(path, file, { contentType: file.type }));
        bg_url = db.storage.from('sitio').getPublicUrl(path).data.publicUrl;
      }
      state.settings = check(await db.from('site_settings').update({
        title: $('editTitle').value.trim() || 'HU- MORELIA',
        description: $('editDesc').value.trim(),
        bg_url
      }).eq('id', 1).select().single());
      $('bgInput').value = '';
      render();
      toast('Cambios guardados en la nube');
    });

    onSubmit('productForm', async () => {
      const name = $('prodName').value.trim();
      const price = Number($('prodPrice').value);
      if (!name || !Number.isFinite(price) || price < 0) return toast('Revisa el nombre y el precio', true);
      const product = check(await db.from('products')
        .insert({ name, price, description: $('prodDesc').value.trim() }).select().single());
      state.products.push(product);
      $('productForm').reset();
      render();
      toast('Producto agregado');
    });

    // ---------- Pedidos y archivos ----------
    onSubmit('checkoutForm', async () => {
      if (!state.cart.length) return toast('Carrito vacío', true);
      if (!state.user) {
        showView('account');
        return toast('Inicia sesión para confirmar tu pedido', true);
      }
      const customer = $('payCustomer').value.trim();
      if (!customer) return toast('Ingresa el nombre del comprador', true);
      const id = check(await db.rpc('create_order', {
        p_customer: customer, p_method: $('payMethod').value, p_items: state.cart
      }));
      state.cart = [];
      saveCart();
      render();
      showView('account');
      toast(`Pedido #${id} guardado`);
      await loadOrders();
    });

    $('fileInput').addEventListener('change', event => {
      const input = event.target;
      const selected = Array.from(input.files);
      run(input, async () => {
        const allowed = ['image/jpeg', 'image/png', 'image/webp', 'application/pdf'];
        const failed = [];
        for (const file of selected) {
          try {
            if (!allowed.includes(file.type)) throw new Error('formato no permitido');
            if (file.size > 10 * 1024 * 1024) throw new Error('supera 10 MB');
            const path = `${state.user.id}/${Date.now()}-${Math.random().toString(36).slice(2)}`;
            check(await db.storage.from('comprobantes').upload(path, file, { contentType: file.type }));
            check(await db.from('files').insert({ path, name: file.name, size: file.size, type: file.type }));
          } catch (error) { failed.push(`${file.name}: ${friendlyError(error)}`); }
        }
        input.value = '';
        await loadFiles();
        toast(failed.length ? failed.join(' · ') : 'Archivos guardados en la nube', failed.length > 0);
      });
    });

    // ---------- Botones ----------
    document.addEventListener('click', event => {
      const button = event.target.closest('button');
      if (!button) return;
      if (button.dataset.view) return showView(button.dataset.view);
      const id = Number(button.dataset.id);

      switch (button.dataset.action) {
        case 'add': {
          const item = state.cart.find(i => i.id === id);
          if (item) item.qty = Math.min(999, item.qty + 1);
          else state.cart.push({ id, qty: 1 });
          saveCart(); render(); toast('Carrito actualizado');
          break;
        }
        case 'less': {
          const item = state.cart.find(i => i.id === id);
          if (item) item.qty--;
          state.cart = state.cart.filter(i => i.qty > 0);
          saveCart(); render();
          break;
        }
        case 'logout':
          run(button, async () => { check(await db.auth.signOut({ scope: 'local' })); toast('Sesión cerrada'); });
          break;
        case 'delete-product':
          if (confirm('¿Borrar este producto?')) run(button, async () => {
            check(await db.from('products').delete().eq('id', id));
            await loadPublic();
            toast('Producto borrado');
          });
          break;
        case 'delete-file': {
          const file = state.files.find(f => f.id === id);
          if (file && confirm(`¿Eliminar ${file.name}?`)) run(button, async () => {
            check(await db.storage.from('comprobantes').remove([file.path]));
            check(await db.from('files').delete().eq('id', id));
            await loadFiles();
            toast('Archivo eliminado');
          });
          break;
        }
      }
    });

    // ---------- Humo ----------
    (function initSmoke() {
      if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
      const canvas = $('smokeCanvas');
      const ctx = canvas.getContext('2d');
      if (!ctx) return;
      let w, h;
      const resize = () => { w = canvas.width = innerWidth; h = canvas.height = innerHeight; };
      addEventListener('resize', resize);
      resize();
      const palette = ['rgba(240,215,125,.16)', 'rgba(31,157,85,.14)', 'rgba(235,232,222,.13)', 'rgba(220,38,38,.09)'];
      const puffs = Array.from({ length: innerWidth < 700 ? 14 : 28 }, (_, i) => ({
        x: Math.random() * w, y: Math.random() * h, r: 90 + Math.random() * 180,
        vx: (Math.random() - .5) * .5, vy: -(.35 + Math.random() * .75),
        phase: Math.random() * Math.PI * 2, color: palette[i % palette.length]
      }));
      (function tick() {
        ctx.clearRect(0, 0, w, h);
        for (const p of puffs) {
          p.phase += .014;
          p.x += p.vx + Math.sin(p.phase) * .55;
          p.y += p.vy;
          if (p.y + p.r < -80) { p.y = h + p.r; p.x = Math.random() * w; }
          const g = ctx.createRadialGradient(p.x, p.y, p.r * .06, p.x, p.y, p.r);
          g.addColorStop(0, p.color);
          g.addColorStop(.55, 'rgba(212,175,55,.04)');
          g.addColorStop(1, 'rgba(0,0,0,0)');
          ctx.fillStyle = g;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
        }
        requestAnimationFrame(tick);
      })();
    })();

    // ---------- Inicio ----------
    render();
    if (!db) {
      $('notice').hidden = false;
      $('notice').textContent = configured
        ? 'No se pudo cargar Supabase. Revisa tu conexión o el bloqueador de anuncios.'
        : 'Falta pegar la URL y la clave publishable de Supabase en el código.';
    } else {
      run(null, loadPublic);
      db.auth.onAuthStateChange((_event, session) => {
        setTimeout(() => run(null, () => handleSession(session)), 0);
      });
    }
  </script>
</body>
</html>

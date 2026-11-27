/* Vien Tuan Dat — site behaviour
   - mobile menu + theme toggle
   - scroll rail with a train that follows the page
   - station "arrivals" (branch lines draw in, departure board flips)
   - "Arriving at …" announcer and line-colour hand-off between sections
   - night skyline for the terminus */
(function () {
  'use strict';

  var root = document.documentElement;

  /* ---------- Menu ---------- */
  var menuToggle = document.querySelector('.menu-toggle');
  var navLinks = document.querySelector('.nav-links');
  function closeMenu() {
    navLinks.classList.remove('open');
    menuToggle.setAttribute('aria-expanded', 'false');
  }
  menuToggle.addEventListener('click', function () {
    var open = navLinks.classList.toggle('open');
    menuToggle.setAttribute('aria-expanded', String(open));
  });
  navLinks.querySelectorAll('a').forEach(function (a) { a.addEventListener('click', closeMenu); });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') closeMenu(); });

  /* ---------- Theme ---------- */
  var themeToggle = document.querySelector('.theme-toggle');
  var themeMeta = document.querySelector('meta[name="theme-color"]');
  function syncTheme() {
    var dark = root.classList.contains('dark');
    themeToggle.textContent = dark ? '☀' : '☾';
    themeToggle.setAttribute('aria-label', dark ? 'Switch to light mode' : 'Switch to dark mode');
    themeToggle.setAttribute('title', dark ? 'Light mode' : 'Dark mode');
    if (themeMeta) themeMeta.setAttribute('content', dark ? '#0d121a' : '#f3f4f1');
  }
  themeToggle.addEventListener('click', function () {
    var dark = root.classList.toggle('dark');
    try { localStorage.setItem('theme', dark ? 'dark' : 'light'); } catch (e) {}
    syncTheme();
  });
  syncTheme();

  /* ---------- Stations ---------- */
  var sections = Array.prototype.slice.call(document.querySelectorAll('main > section[data-station]'));
  var n = sections.length;
  if (!n) return;

  var lineVar = function (s) { return 'var(--l-' + s.dataset.line + ')'; };

  // Build the rail: evenly spaced stations, each segment in the colour of the section it leads out of
  var rail = document.createElement('nav');
  rail.className = 'rail';
  rail.setAttribute('aria-label', 'Page stations');

  var stops = [];
  for (var i = 0; i < n - 1; i++) {
    var a = (i / (n - 1) * 100).toFixed(3) + '%';
    var b = ((i + 1) / (n - 1) * 100).toFixed(3) + '%';
    stops.push(lineVar(sections[i]) + ' ' + a + ' ' + b);
  }
  var fill = document.createElement('div');
  fill.className = 'rail-fill';
  fill.style.background = 'linear-gradient(to bottom, ' + stops.join(', ') + ')';
  var track = document.createElement('div');
  track.className = 'rail-track';
  track.appendChild(fill);

  var list = document.createElement('ol');
  list.className = 'rail-stops';
  var railItems = sections.map(function (s, idx) {
    var li = document.createElement('li');
    li.style.top = (idx / (n - 1) * 100) + '%';
    li.setAttribute('data-line', s.dataset.line);
    var link = document.createElement('a');
    link.href = '#' + s.id;
    link.innerHTML = '<span class="rail-dot"></span><span class="rail-label"><b></b><span></span></span>';
    link.querySelector('b').textContent = s.dataset.code;
    link.querySelector('.rail-label > span').textContent = s.dataset.station;
    link.setAttribute('aria-label', s.dataset.station);
    li.appendChild(link);
    list.appendChild(li);
    return li;
  });

  // Rail train, seen from above: three cars, nose at the bottom (direction of travel)
  var train = document.createElement('div');
  train.className = 'rail-train';
  train.setAttribute('aria-hidden', 'true');
  train.innerHTML =
    '<svg viewBox="0 0 22 74" focusable="false">' +
      '<rect class="rt-outline" x="-2" y="-2" width="26" height="78" rx="10"/>' +
      '<rect class="rt-car" x="1" y="1" width="20" height="21" rx="5"/>' +
      '<rect class="rt-car" x="1" y="25" width="20" height="21" rx="2"/>' +
      '<path class="rt-car" d="M1 49h20v14c0 6-4 10-10 10S1 69 1 63z"/>' +
      '<rect class="rt-glass" x="5" y="5" width="12" height="3" rx="1.5" opacity=".45"/>' +
      '<rect class="rt-glass" x="5" y="29" width="12" height="3" rx="1.5" opacity=".45"/>' +
      '<rect class="rt-glass" x="5" y="39" width="12" height="3" rx="1.5" opacity=".45"/>' +
      '<rect class="rt-glass" x="5" y="53" width="12" height="3" rx="1.5" opacity=".45"/>' +
      '<path class="rt-glass" d="M4 61h14c0 4-3 7-7 7s-7-3-7-7z"/>' +
      '<circle class="rt-light" cx="5.5" cy="69" r="1.3"/><circle class="rt-light" cx="16.5" cy="69" r="1.3"/>' +
    '</svg>';

  // A small side-view train that pulls into each station sign
  var trainSide =
    '<svg viewBox="0 0 78 22" focusable="false">' +
      '<rect x="0" y="2" width="36" height="16" rx="3"/>' +
      '<path d="M39 2h26c7 0 12 5 13 11v5H39z"/>' +
      '<g class="bt-win"><rect x="4" y="5.5" width="7" height="5" rx="1"/><rect x="14" y="5.5" width="7" height="5" rx="1"/><rect x="24" y="5.5" width="7" height="5" rx="1"/>' +
      '<rect x="43" y="5.5" width="7" height="5" rx="1"/><rect x="53" y="5.5" width="7" height="5" rx="1"/><path d="M63 5.5h4c3 0 6 2 7 5h-11z"/></g>' +
      '<circle cx="8" cy="19.5" r="2.4"/><circle cx="28" cy="19.5" r="2.4"/><circle cx="47" cy="19.5" r="2.4"/><circle cx="68" cy="19.5" r="2.4"/>' +
    '</svg>';

  rail.appendChild(track);
  rail.appendChild(list);
  rail.appendChild(train);
  document.body.appendChild(rail);

  var navAnchors = Array.prototype.slice.call(navLinks.querySelectorAll('a'));
  var progressBar = document.querySelector('.header-progress span');
  var announcer = document.querySelector('.announcer');
  var annName = announcer.querySelector('.ann-name');
  var annLabel = announcer.querySelector('.ann-label');

  /* Scroll → position on the line.
     Each station has a trigger scroll value (when its section reaches ~35% of the viewport).
     The train interpolates between triggers, so it sits exactly on a dot when that station becomes active. */
  var signs = Array.prototype.slice.call(document.querySelectorAll('.station-sign'));
  var branchTrains = sections.map(function (s) {
    var sign = s.querySelector('.station-sign');
    if (!sign) return null;
    var bt = document.createElement('span');
    bt.className = 'branch-train';
    bt.setAttribute('aria-hidden', 'true');
    bt.innerHTML = trainSide;
    sign.appendChild(bt);
    return bt;
  });
  var headerTrain = document.querySelector('.header-train');
  var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var lastY = window.scrollY;
  var goingUp = false;
  var triggers = [];
  var maxScroll = 1;
  var active = -1;
  var userScrolled = false;
  var ticking = false;
  var annTimer = null;

  function measure() {
    maxScroll = Math.max(1, root.scrollHeight - window.innerHeight);
    var offset = window.innerHeight * 0.35;
    var prev = -Infinity;
    triggers = sections.map(function (s, idx) {
      var t = idx === 0 ? 0 : s.getBoundingClientRect().top + window.scrollY - offset;
      t = Math.min(Math.max(t, 0), maxScroll);
      if (t <= prev) t = prev + 1;
      prev = t;
      return t;
    });
    // Branch lines start exactly at the rail when it is visible
    var railOn = window.getComputedStyle(rail).display !== 'none';
    var railX = rail.getBoundingClientRect().left + 9;
    signs.forEach(function (sign) {
      if (railOn) sign.style.setProperty('--branch-w', Math.max(0, sign.getBoundingClientRect().left - 10 - railX) + 'px');
      else sign.style.removeProperty('--branch-w');
    });
    update();
  }

  function update() {
    ticking = false;
    var y = Math.min(Math.max(window.scrollY, 0), maxScroll);
    var idx = 0;
    while (idx < n - 1 && y >= triggers[idx + 1]) idx++;
    if (y >= maxScroll - 2) idx = n - 1;

    // Direction of travel: the trains turn to face the way you're scrolling
    if (Math.abs(window.scrollY - lastY) > 2) {
      var up = window.scrollY < lastY;
      if (up !== goingUp) {
        goingUp = up;
        train.classList.toggle('up', up);
        if (headerTrain) headerTrain.classList.toggle('up', up);
      }
      lastY = window.scrollY;
    }

    var pos;
    if (idx >= n - 1) {
      pos = 1;
    } else {
      var span = Math.max(1, triggers[idx + 1] - triggers[idx]);
      var t = Math.min(1, Math.max(0, (y - triggers[idx]) / span));
      pos = (idx + dwell(t)) / (n - 1);
    }
    rail.style.setProperty('--pos', pos.toFixed(4));
    var frac = y / maxScroll;
    progressBar.style.transform = 'scaleX(' + frac.toFixed(4) + ')';
    if (headerTrain) headerTrain.style.setProperty('--hp', (frac * root.clientWidth).toFixed(1) + 'px');

    if (idx !== active) setActive(idx);
  }

  // The train waits at each station for a moment, then accelerates out and brakes into the next
  function dwell(t) {
    var a = 0.12, b = 0.88;
    if (t <= a) return 0;
    if (t >= b) return 1;
    var u = (t - a) / (b - a);
    return u * u * (3 - 2 * u);
  }

  var parked = null;
  function pullIn(idx) {
    var bt = branchTrains[idx];
    if (!bt || bt === parked) return;
    if (parked) {
      var old = parked;
      old.classList.remove('in');
      old.classList.add('out');
      setTimeout(function () { old.classList.remove('out'); }, 650);
    }
    parked = bt;
    if (reduceMotion) { bt.classList.add('in'); return; }
    bt.classList.remove('in', 'out');
    void bt.offsetWidth; // restart the run from the rail
    bt.classList.add('in');
  }

  function setActive(idx) {
    var previous = active;
    active = idx;
    var s = sections[idx];
    root.style.setProperty('--current', lineVar(s));

    railItems.forEach(function (li, j) {
      li.classList.toggle('is-active', j === idx);
      li.classList.toggle('is-passed', j < idx);
      var link = li.firstChild;
      if (j === idx) link.setAttribute('aria-current', 'location'); else link.removeAttribute('aria-current');
    });
    navAnchors.forEach(function (a) {
      if (a.getAttribute('href') === '#' + s.id) a.setAttribute('aria-current', 'true');
      else a.removeAttribute('aria-current');
    });

    if (userScrolled && previous !== -1 && idx > 0) announce(s, idx > previous);
    if (idx > 0 && (userScrolled || previous === -1)) pullIn(idx);
  }

  function announce(s, forward) {
    annLabel.textContent = forward ? 'Arriving at' : 'Returning to';
    annName.textContent = s.dataset.station;
    announcer.style.setProperty('--ann', lineVar(s));
    announcer.classList.add('show');
    clearTimeout(annTimer);
    annTimer = setTimeout(function () { announcer.classList.remove('show'); }, 1600);
  }

  window.addEventListener('scroll', function () {
    userScrolled = true;
    if (!ticking) { ticking = true; window.requestAnimationFrame(update); }
  }, { passive: true });
  window.addEventListener('resize', measure);
  window.addEventListener('load', measure);
  if (document.fonts && document.fonts.ready) document.fonts.ready.then(measure);
  if ('ResizeObserver' in window) new ResizeObserver(measure).observe(document.querySelector('main'));
  measure();

  /* ---------- Arrivals ---------- */
  if ('IntersectionObserver' in window) {
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) { e.target.classList.add('arrived'); io.unobserve(e.target); }
      });
    }, { rootMargin: '0px 0px -22% 0px' });
    sections.forEach(function (s) { io.observe(s); });
  } else {
    sections.forEach(function (s) { s.classList.add('arrived'); });
  }

  /* ---------- Researcher pass: railway sleepers ---------- */
  var sleepers = document.querySelector('.pr-sleepers');
  if (sleepers) {
    var sl = '';
    for (var sx = 4; sx < 380; sx += 13) sl += '<rect x="' + sx + '" y="29" width="5" height="9" rx="1"/>';
    sleepers.innerHTML = sl;
  }

  /* ---------- Terminus skyline ---------- */
  var sky = document.querySelector('.skyline');
  if (sky) {
    var W = 1440, H = 230, ground = 200;
    var seed = 11;
    var rnd = function () { seed = (seed * 16807) % 2147483647; return seed / 2147483647; };
    var far = '', near = '', wins = '', x;

    for (x = -20; x < W; ) {               // distant layer
      var fw = 50 + Math.floor(rnd() * 70), fh = 60 + Math.floor(rnd() * 110);
      far += '<rect x="' + x + '" y="' + (ground - fh) + '" width="' + fw + '" height="' + (fh + 40) + '"/>';
      x += fw - 6;
    }
    for (x = 0; x < W; ) {                 // near layer with lit windows
      var bw = 42 + Math.floor(rnd() * 64), bh = 40 + Math.floor(rnd() * 120);
      var top = ground - bh;
      near += '<rect x="' + x + '" y="' + top + '" width="' + (bw - 6) + '" height="' + (bh + 40) + '"/>';
      if (rnd() < .25) near += '<rect x="' + (x + bw / 2 - 4) + '" y="' + (top - 18) + '" width="2" height="18"/>';
      for (var wy = top + 12; wy < ground - 16; wy += 15) {
        for (var wx = x + 7; wx < x + bw - 16; wx += 11) {
          if (rnd() < .16) wins += '<rect x="' + wx + '" y="' + wy + '" width="5" height="7" opacity="' + (.45 + rnd() * .5).toFixed(2) + '"/>';
        }
      }
      x += bw + Math.floor(rnd() * 10);
    }

    var viaduct = '<rect x="0" y="' + (ground - 8) + '" width="' + W + '" height="7"/>';
    for (x = 30; x < W; x += 150) viaduct += '<rect x="' + x + '" y="' + (ground - 2) + '" width="12" height="' + (H - ground + 2) + '"/>';

    var trainSvg = '';
    for (var c = 0; c < 4; c++) {
      var cx = c * 74;
      trainSvg += '<rect class="car" x="' + cx + '" y="' + (ground - 28) + '" width="70" height="20" rx="' + (c === 3 ? 8 : 3) + '"/>';
      trainSvg += '<rect class="stripe" x="' + cx + '" y="' + (ground - 14) + '" width="70" height="3"/>';
      for (var w = 0; w < 5; w++) trainSvg += '<rect class="win" x="' + (cx + 6 + w * 12) + '" y="' + (ground - 24) + '" width="8" height="7" rx="1"/>';
    }

    sky.innerHTML =
      '<svg viewBox="0 0 ' + W + ' ' + H + '" preserveAspectRatio="xMidYMax slice" focusable="false">' +
        '<g class="sky-far">' + far + '</g>' +
        '<g class="sky-b">' + near + '</g>' +
        '<g class="sky-w">' + wins + '</g>' +
        '<g class="sky-train">' + trainSvg + '</g>' +
        '<g class="sky-viaduct">' + viaduct + '</g>' +
      '</svg>';
  }
})();

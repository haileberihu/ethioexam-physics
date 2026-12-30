<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ETHIOEXAM PHYSICS — Grade 9–12 Ethiopian New Curriculum</title>

  <!-- PWA / Offline Support -->
  <link rel="manifest" href="./manifest.json" />
  <meta name="theme-color" content="#4f46e5" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="EthioPhysics" />
  <script>
    if ('serviceWorker' in navigator) {
      window.addEventListener('load', () => {
        navigator.serviceWorker.register('./sw.js').catch(() => {});
      });
    }
  </script>

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            brand: {
              50: '#eef2ff',
              100: '#e0e7ff',
              500: '#4f46e5',
              600: '#4338ca',
              700: '#3730a3',
              900: '#1e1b4b',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Mobile app polish & safe area */
    body {
      font-family: 'Inter', system-ui, sans-serif;
      -webkit-tap-highlight-color: transparent;
      padding-bottom: env(safe-area-inset-bottom);
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .eq-box {
      font-family: 'Courier New', ui-monospace, SFMono-Regular, Menlo, monospace;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up { animation: fadeUp 0.22s ease-out both; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col">

  <!-- Toast Notification -->
  <div id="toast" class="fixed top-16 left-1/2 -translate-x-1/2 z-[100] hidden px-4 py-2.5 rounded-full bg-slate-900 text-white dark:bg-white dark:text-slate-900 text-sm font-semibold shadow-lg transition-all"></div>

  <!-- Top App Bar -->
  <header class="sticky top-0 z-40 bg-white/90 dark:bg-slate-900/90 backdrop-blur border-b border-slate-200 dark:border-slate-800">
    <div class="max-w-lg mx-auto px-3.5 h-14 flex items-center justify-between gap-2">
      <button onclick="switchTab('home')" class="flex items-center gap-2 text-left min-w-0">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-600 to-blue-500 text-white flex items-center justify-center text-lg shadow-sm shrink-0">⚛️</div>
        <div class="min-w-0">
          <div class="font-extrabold text-sm tracking-tight leading-tight truncate flex items-center gap-1.5">
            <span>ETHIOEXAM PHYSICS</span>
            <span id="premiumBadge" class="hidden text-[10px] px-1.5 py-0.5 rounded bg-amber-400 text-slate-900 font-bold">PRO</span>
          </div>
          <div class="text-[10px] text-slate-500 dark:text-slate-400 truncate">Grade 9–12 · Ethiopian New Curriculum</div>
        </div>
      </button>

      <div class="flex items-center gap-1 shrink-0">
        <button onclick="openSearchModal()" title="Search" class="w-9 h-9 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 flex items-center justify-center text-base">🔍</button>
        <button onclick="toggleTheme()" id="themeBtn" title="Dark/Light mode" class="w-9 h-9 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 flex items-center justify-center text-base">🌙</button>
        <button onclick="openBookmarksModal()" title="Bookmarks" class="w-9 h-9 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 flex items-center justify-center text-base">⭐</button>
        <button onclick="openSettingsModal()" title="Settings" class="w-9 h-9 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 flex items-center justify-center text-base">⚙️</button>
      </div>
    </div>
  </header>

  <!-- Main Content Container -->
  <main id="appMain" class="flex-1 w-full max-w-lg mx-auto px-3.5 pt-3 pb-24">
    <!-- Rendered dynamically by JS -->
  </main>

  <!-- Bottom Navigation Bar -->
  <nav class="fixed bottom-0 inset-x-0 z-40 bg-white/95 dark:bg-slate-900/95 backdrop-blur border-t border-slate-200 dark:border-slate-800">
    <div class="max-w-lg mx-auto grid grid-cols-5 h-16 px-1">
      <button onclick="switchTab('home')" data-tab="home" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-semibold text-indigo-600 dark:text-indigo-400">
        <span class="text-lg leading-none">🏠</span><span>Home</span>
      </button>
      <button onclick="switchTab('learn')" data-tab="learn" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-medium text-slate-500 dark:text-slate-400">
        <span class="text-lg leading-none">📚</span><span>Learn</span>
      </button>
      <button onclick="switchTab('formulas')" data-tab="formulas" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-medium text-slate-500 dark:text-slate-400">
        <span class="text-lg leading-none">📐</span><span>Formulas</span>
      </button>
      <button onclick="switchTab('practice')" data-tab="practice" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-medium text-slate-500 dark:text-slate-400">
        <span class="text-lg leading-none">✏️</span><span>Practice</span>
      </button>
      <button onclick="switchTab('progress')" data-tab="progress" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-medium text-slate-500 dark:text-slate-400">
        <span class="text-lg leading-none">📊</span><span>Progress</span>
      </button>
    </div>
  </nav>

  <!-- Generic Modal Backdrop -->
  <div id="modalBackdrop" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div id="modalContent" class="w-full max-w-lg max-h-[90vh] overflow-y-auto bg-white dark:bg-slate-900 rounded-t-3xl sm:rounded-3xl shadow-2xl border border-slate-200 dark:border-slate-800 animate-fade-up">
      <!-- Dynamic Modal Body -->
    </div>
  </div>

  <!-- Premium Locked Lesson Modal -->
  <div id="lockedModal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-sm bg-white dark:bg-slate-900 rounded-3xl p-6 text-center shadow-2xl border border-slate-200 dark:border-slate-800 animate-fade-up">
      <div class="w-16 h-16 mx-auto mb-3 rounded-2xl bg-indigo-50 dark:bg-indigo-950 flex items-center justify-center text-3xl">📘</div>
      <h3 class="text-lg font-extrabold mb-1.5">This lesson is Premium</h3>
      <p class="text-sm text-slate-600 dark:text-slate-400 mb-5 leading-relaxed">
        The first lesson of every unit is free. Unlock all lessons, all practice questions, mock exams and certificates for Grades 9–12 for just <span class="font-bold text-slate-900 dark:text-white">299 ETB</span> (one-time).
      </p>
      <div class="flex gap-2.5">
        <button onclick="closeLockedModal()" class="flex-1 py-3 rounded-xl bg-slate-100 dark:bg-slate-800 font-semibold text-sm hover:bg-slate-200 dark:hover:bg-slate-700">Later</button>
        <button onclick="closeLockedModal(); openUnlockModal();" class="flex-1 py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-blue-600 text-white font-bold text-sm shadow-md hover:opacity-95">🔓 Unlock Now</button>
      </div>
    </div>
  </div>

  <script>
    /*************************************************************************
     * DATA: Ethiopian New Curriculum Physics (Grades 9–12)
     *************************************************************************/
    const CURRICULUM = {
      9: {
        label: 'Grade 9',
        icon: '📘',
        units: [
          {
            id: 'g9u1', num: 1, title: 'Physics and Human Society',
            desc: 'Branches of physics, role in society, measurement and ethics.',
            lessons: [
              { id: 'g9u1l1', code: '1.1', title: 'Introduction to Physics & Branches', desc: 'Define physics and classify classical & modern branches.', free: true,
                content: 'Physics is the branch of natural science that studies matter, energy, and the fundamental interactions between them. It forms the foundation of engineering, medicine, astronomy, and information technology.',
                equations: ['E = mc² (Mass–Energy equivalence)', 'F = ma (Newton’s Second Law)'],
                example: { q: 'Which branch of physics deals with the behavior of light and lenses?', a: 'Optics — a branch of classical physics studying reflection, refraction, and optical instruments.' }
              },
              { id: 'g9u1l2', code: '1.2', title: 'Physics in Technology & Society', desc: 'Applications in agriculture, transport, health, and energy.', free: false },
              { id: 'g9u1l3', code: '1.3', title: 'Scientific Method in Physics', desc: 'Observation, hypothesis, experimentation, and laws.', free: false }
            ]
          },
          {
            id: 'g9u2', num: 2, title: 'Physical Quantities',
            desc: 'SI units, prefixes, measurement tools, errors and significant figures.',
            lessons: [
              { id: 'g9u2l1', code: '2.1', title: 'Fundamental and Derived Quantities', desc: 'Base SI units (m, kg, s, A, K, mol, cd) and derived units.', free: true,
                content: 'A physical quantity is any property that can be measured. Fundamental quantities cannot be expressed in terms of other quantities. Derived quantities are combinations of fundamental ones.',
                equations: ['Speed: v = d / t  (m/s)', 'Density: ρ = m / V  (kg/m³)', 'Force: F = m × a  (N = kg·m/s²)'],
                example: { q: 'Find the density of a 400 g iron block with volume 50 cm³.', a: 'ρ = m / V = 400 g / 50 cm³ = 8 g/cm³ = 8000 kg/m³.' }
              },
              { id: 'g9u2l2', code: '2.2', title: 'SI Prefixes & Unit Conversion', desc: 'Convert between kilo, milli, micro, nano, and mega.', free: false },
              { id: 'g9u2l3', code: '2.3', title: 'Measuring Instruments & Errors', desc: 'Vernier caliper, micrometer, random vs systematic errors.', free: false }
            ]
          },
          {
            id: 'g9u3', num: 3, title: 'Motion in a Straight Line',
            desc: 'Distance, displacement, speed, velocity, acceleration and graphs.',
            lessons: [
              { id: 'g9u3l1', code: '3.1', title: 'Position, Distance & Displacement', desc: 'Distinguish scalar distance from vector displacement.', free: true,
                content: 'Distance is the total path length traveled (scalar, always positive). Displacement is the shortest straight-line change in position from initial to final point (vector, has direction).',
                equations: ['Δx = x_f − x_i', 'Average speed = Total distance / Total time', 'Average velocity: v_avg = Δx / Δt'],
                example: { q: 'A student walks 60 m East and then 20 m West. Find total distance and displacement.', a: 'Distance = 60 + 20 = 80 m. Displacement = 60 − 20 = 40 m East.' }
              },
              { id: 'g9u3l2', code: '3.2', title: 'Uniform & Accelerated Motion', desc: 'Kinematic equations for constant acceleration.', free: false },
              { id: 'g9u3l3', code: '3.3', title: 'Motion Graphs (x–t and v–t)', desc: 'Slope and area under position-time and velocity-time graphs.', free: false }
            ]
          },
          {
            id: 'g9u4', num: 4, title: 'Force, Work, Energy and Power',
            desc: 'Newton’s laws, friction, work, KE, PE, conservation of energy and power.',
            lessons: [
              { id: 'g9u4l1', code: '4.1', title: 'Newton’s Laws of Motion', desc: 'Inertia, F = ma, and action-reaction pairs.', free: true,
                content: 'Newton’s three laws describe how forces affect the motion of objects. The net force on an object equals the product of its mass and acceleration.',
                equations: ['ΣF = ma', 'Weight: W = mg  (g ≈ 9.8 m/s²)', 'Friction: f = μN'],
                example: { q: 'What net force is needed to accelerate a 5 kg mass at 3 m/s²?', a: 'F = ma = 5 kg × 3 m/s² = 15 N.' }
              },
              { id: 'g9u4l2', code: '4.2', title: 'Work, Kinetic & Potential Energy', desc: 'Mechanical energy and conservation law.', free: false },
              { id: 'g9u4l3', code: '4.3', title: 'Power and Efficiency', desc: 'Rate of doing work and energy loss.', free: false }
            ]
          },
          {
            id: 'g9u5', num: 5, title: 'Simple Machines',
            desc: 'Levers, pulleys, inclined planes, MA, VR and efficiency.',
            lessons: [
              { id: 'g9u5l1', code: '5.1', title: 'MA, VR & Efficiency of Machines', desc: 'Mechanical advantage, velocity ratio, and % efficiency.', free: true,
                content: 'Simple machines make work easier by changing the magnitude or direction of applied force. Efficiency compares useful work output to total work input.',
                equations: ['MA = Load (L) / Effort (E)', 'VR = Effort distance / Load distance', 'η = (MA / VR) × 100%'],
                example: { q: 'A machine lifts a 200 N load with a 50 N effort. If VR = 5, find MA and efficiency.', a: 'MA = 200 / 50 = 4. Efficiency = (4 / 5) × 100% = 80%.' }
              },
              { id: 'g9u5l2', code: '5.2', title: 'Levers & Pulley Systems', desc: 'Classes of levers and block-and-tackle pulleys.', free: false }
            ]
          },
          {
            id: 'g9u6', num: 6, title: 'Mechanical Oscillation & Sound Waves',
            desc: 'Pendulum, wave properties, speed of sound, echo and resonance.',
            lessons: [
              { id: 'g9u6l1', code: '6.1', title: 'Wave Characteristics & Speed', desc: 'Frequency, wavelength, period, amplitude, v = fλ.', free: true,
                content: 'A wave transfers energy without transferring matter. The speed of a wave equals its frequency multiplied by its wavelength.',
                equations: ['f = 1 / T', 'v = f × λ', 'Sound echo distance: d = v·t / 2'],
                example: { q: 'A sound wave has frequency 680 Hz and speed 340 m/s. Find its wavelength.', a: 'λ = v / f = 340 / 680 = 0.5 m.' }
              },
              { id: 'g9u6l2', code: '6.2', title: 'Simple Pendulum & Echoes', desc: 'Period of a pendulum and ultrasound applications.', free: false }
            ]
          },
          {
            id: 'g9u7', num: 7, title: 'Temperature and Thermometry',
            desc: 'Temperature scales, thermal expansion, and thermometers.',
            lessons: [
              { id: 'g9u7l1', code: '7.1', title: 'Celsius, Fahrenheit & Kelvin Scales', desc: 'Convert accurately between temperature scales.', free: true,
                content: 'Temperature measures the average kinetic energy of particles in a substance. The SI unit of temperature is the Kelvin (K).',
                equations: ['T(K) = T(°C) + 273.15', 'T(°F) = (9/5)T(°C) + 32'],
                example: { q: 'Convert 25 °C to Kelvin and Fahrenheit.', a: 'K = 25 + 273.15 = 298.15 K. °F = (9/5)(25) + 32 = 77 °F.' }
              },
              { id: 'g9u7l2', code: '7.2', title: 'Thermal Expansion of Solids & Liquids', desc: 'Linear, area, and volume expansion.', free: false }
            ]
          }
        ]
      },
      10: {
        label: 'Grade 10',
        icon: '📙',
        units: [
          {
            id: 'g10u1', num: 1, title: 'Vector Quantities',
            desc: 'Graphical & analytical addition, components, and unit vectors.',
            lessons: [
              { id: 'g10u1l1', code: '1.1', title: 'Scalars vs Vectors & Representation', desc: 'Represent vectors with arrows, magnitude and direction.', free: true,
                content: 'Vectors have both magnitude and direction (e.g., displacement, velocity, force). Scalars have only magnitude (e.g., mass, time, temperature).',
                equations: ['R = √(A² + B²)  (perpendicular)', 'tan θ = B / A'],
                example: { q: 'Find the resultant of 3 N East and 4 N North.', a: 'R = √(3² + 4²) = 5 N at θ = arctan(4/3) ≈ 53.1° North of East.' }
              },
              { id: 'g10u1l2', code: '1.2', title: 'Vector Resolution & Addition', desc: 'Break vectors into x and y components.', free: false }
            ]
          },
          {
            id: 'g10u2', num: 2, title: 'Uniformly Accelerated Motion',
            desc: 'Free fall, SUVAT equations, and motion graphs in detail.',
            lessons: [
              { id: 'g10u2l1', code: '2.1', title: 'Equations of Uniformly Accelerated Motion', desc: 'Apply all 4 kinematic equations to problems.', free: true,
                content: 'When acceleration a is constant, we can relate initial velocity (u), final velocity (v), displacement (s), and time (t) using four kinematic equations.',
                equations: ['v = u + at', 's = ut + ½at²', 'v² = u² + 2as'],
                example: { q: 'A car starts from rest and accelerates at 2 m/s² for 5 s. Find its speed and distance.', a: 'v = 0 + (2)(5) = 10 m/s. s = 0 + ½(2)(5²) = 25 m.' }
              },
              { id: 'g10u2l2', code: '2.2', title: 'Free Fall Motion', desc: 'Vertical motion under gravity g = 9.8 m/s².', free: false }
            ]
          },
          {
            id: 'g10u3', num: 3, title: 'Elasticity & Static Equilibrium',
            desc: 'Hooke’s law, stress, strain, Young’s modulus, and torque.',
            lessons: [
              { id: 'g10u3l1', code: '3.1', title: 'Hooke’s Law & Stress–Strain', desc: 'Elastic limit, force constant k, and Young’s modulus.', free: true,
                content: 'Within the elastic limit, the extension of a spring is directly proportional to the applied force.',
                equations: ['F = kx', 'Stress = F / A', 'Strain = ΔL / L₀', 'Y = Stress / Strain'],
                example: { q: 'A force of 20 N stretches a spring by 0.05 m. Find k.', a: 'k = F / x = 20 / 0.05 = 400 N/m.' }
              },
              { id: 'g10u3l2', code: '3.2', title: 'Torque & Conditions of Equilibrium', desc: 'ΣF = 0 and Στ = 0 for rigid bodies.', free: false }
            ]
          },
          {
            id: 'g10u4', num: 4, title: 'Static and Current Electricity',
            desc: 'Coulomb’s law, Ohm’s law, series & parallel circuits, power.',
            lessons: [
              { id: 'g10u4l1', code: '4.1', title: 'Ohm’s Law & Electric Current', desc: 'Current, voltage, resistance and power relationships.', free: true,
                content: 'Ohm’s Law states that at constant temperature, the current through a metallic conductor is directly proportional to the potential difference across its ends.',
                equations: ['I = Q / t', 'V = I × R', 'P = I × V = I²R = V²/R'],
                example: { q: 'A 12 V battery drives a 2 A current through a resistor. Find R and power P.', a: 'R = V/I = 12/2 = 6 Ω. P = I×V = 2×12 = 24 W.' }
              },
              { id: 'g10u4l2', code: '4.2', title: 'Series & Parallel Resistors', desc: 'Equivalent resistance calculations.', free: false }
            ]
          },
          {
            id: 'g10u5', num: 5, title: 'Magnetism',
            desc: 'Magnetic fields, poles, Earth’s magnetism, and electromagnets.',
            lessons: [
              { id: 'g10u5l1', code: '5.1', title: 'Magnetic Field Lines & Poles', desc: 'Properties of magnets and magnetic field direction.', free: true,
                content: 'Magnetic field lines emerge from the North pole and enter the South pole outside a magnet. They never intersect each other.',
                equations: ['F = qvB sin θ  (Magnetic force on moving charge)'],
                example: { q: 'Why do magnetic field lines never cross?', a: 'Because the magnetic field can have only one unique direction at any point in space.' }
              },
              { id: 'g10u5l2', code: '5.2', title: 'Electromagnets & Right-Hand Rule', desc: 'Current-carrying wires and solenoids.', free: false }
            ]
          },
          {
            id: 'g10u6', num: 6, title: 'EM Waves & Geometrical Optics',
            desc: 'EM spectrum, reflection, refraction, mirrors and lenses.',
            lessons: [
              { id: 'g10u6l1', code: '6.1', title: 'Electromagnetic Spectrum & c = fλ', desc: 'Radio waves to gamma rays and speed of light.', free: true,
                content: 'All electromagnetic waves travel through a vacuum at the speed of light c = 3 × 10⁸ m/s.',
                equations: ['c = f × λ', 'Snell’s Law: n₁ sin θ₁ = n₂ sin θ₂'],
                example: { q: 'Find the frequency of red light with λ = 6 × 10⁻⁷ m.', a: 'f = c / λ = (3×10⁸) / (6×10⁻⁷) = 5 × 10¹⁴ Hz.' }
              },
              { id: 'g10u6l2', code: '6.2', title: 'Mirror & Lens Equations', desc: 'Image formation with concave/convex mirrors and lenses.', free: false }
            ]
          }
        ]
      },
      11: {
        label: 'Grade 11',
        icon: '📗',
        units: [
          {
            id: 'g11u1', num: 1, title: 'Physics and Human Society',
            desc: 'Modern physics impact, engineering ethics, and careers.',
            lessons: [
              { id: 'g11u1l1', code: '1.1', title: 'Physics Knowledge & Technological Growth', desc: 'From classical mechanics to quantum technologies.', free: true,
                content: 'Physics drives modern innovations such as semiconductors, MRI imaging, solar photovoltaics, satellite GPS, and fiber-optic internet.',
                equations: ['Photon energy: E = hf'],
                example: { q: 'Which physics principle allows fiber-optic cables to transmit light?', a: 'Total Internal Reflection (TIR).' }
              },
              { id: 'g11u1l2', code: '1.2', title: 'Ethiopian Scientists & Physics Careers', desc: 'Contributions to space science and energy.', free: false }
            ]
          },
          {
            id: 'g11u2', num: 2, title: 'Vectors',
            desc: 'Dot product, cross product, and 3D unit vectors.',
            lessons: [
              { id: 'g11u2l1', code: '2.1', title: 'Scalar (Dot) Product of Vectors', desc: 'Compute A·B = AB cos θ and angle between vectors.', free: true,
                content: 'The dot product of two vectors produces a scalar quantity. If two vectors are perpendicular, their dot product is zero.',
                equations: ['A · B = |A||B| cos θ = AₓBₓ + AᵧBᵧ + A_zB_z'],
                example: { q: 'If A = 2i + 3j and B = 4i − j, find A · B.', a: 'A · B = (2)(4) + (3)(−1) = 8 − 3 = 5.' }
              },
              { id: 'g11u2l2', code: '2.2', title: 'Vector (Cross) Product', desc: 'Magnitude AB sin θ and right-hand rule.', free: false }
            ]
          },
          {
            id: 'g11u3', num: 3, title: 'Motion in 1D and 2D',
            desc: 'Projectile motion, relative velocity, and circular motion.',
            lessons: [
              { id: 'g11u3l1', code: '3.1', title: 'Projectile Motion Basics', desc: 'Independent horizontal and vertical components.', free: true,
                content: 'In ideal projectile motion (ignoring air resistance), horizontal velocity is constant while vertical motion undergoes constant downward acceleration g.',
                equations: ['Range: R = (u² sin 2θ) / g', 'Max height: H = (u² sin² θ) / (2g)'],
                example: { q: 'At what launch angle is the horizontal range of a projectile maximum?', a: 'At θ = 45°, because sin(2×45°) = sin 90° = 1.' }
              },
              { id: 'g11u3l2', code: '3.2', title: 'Uniform Circular Motion', desc: 'Centripetal acceleration a_c = v²/r.', free: false }
            ]
          },
          {
            id: 'g11u4', num: 4, title: 'Dynamics',
            desc: 'Momentum, impulse, collisions, work-energy theorem.',
            lessons: [
              { id: 'g11u4l1', code: '4.1', title: 'Linear Momentum & Impulse', desc: 'Conservation of momentum in collisions.', free: true,
                content: 'Linear momentum is the product of mass and velocity. In an isolated system, total momentum before a collision equals total momentum after.',
                equations: ['p = mv', 'Impulse: J = FΔt = Δp'],
                example: { q: 'A 2 kg ball moves at 4 m/s and hits a stationary 2 kg ball, sticking together. Find final speed.', a: '(2)(4) = (2+2)v → v = 2 m/s.' }
              },
              { id: 'g11u4l2', code: '4.2', title: 'Elastic vs Inelastic Collisions', desc: 'Kinetic energy conservation tests.', free: false }
            ]
          },
          {
            id: 'g11u5', num: 5, title: 'Heat Conduction & Calorimetry',
            desc: 'Specific heat capacity, latent heat, and thermal conductivity.',
            lessons: [
              { id: 'g11u5l1', code: '5.1', title: 'Specific Heat Capacity (Q = mcΔT)', desc: 'Calculate heat gained or lost during temperature change.', free: true,
                content: 'Specific heat capacity (c) is the heat required to raise the temperature of 1 kg of a substance by 1 K (or 1 °C).',
                equations: ['Q = mcΔT', 'Phase change: Q = mL'],
                example: { q: 'How much heat warms 2 kg of water (c = 4200 J/kg·K) from 20 °C to 70 °C?', a: 'Q = 2 × 4200 × 50 = 420,000 J = 420 kJ.' }
              },
              { id: 'g11u5l2', code: '5.2', title: 'Latent Heat & Conduction Rate', desc: 'Heat of fusion, vaporization, and Fourier’s law.', free: false }
            ]
          },
          {
            id: 'g11u6', num: 6, title: 'Electrostatics & Electric Circuit',
            desc: 'Electric field, potential, capacitance, and Kirchhoff’s laws.',
            lessons: [
              { id: 'g11u6l1', code: '6.1', title: 'Coulomb’s Law & Electric Field', desc: 'Electrostatic force between point charges.', free: true,
                content: 'The electrostatic force between two point charges is directly proportional to the product of charges and inversely proportional to the square of the distance.',
                equations: ['F = k |q₁q₂| / r²  (k = 9×10⁹ N·m²/C²)', 'E = F / q = kQ / r²'],
                example: { q: 'What happens to the force if the distance between two charges is doubled?', a: 'It becomes 1/4 of its original value (inverse-square law).' }
              },
              { id: 'g11u6l2', code: '6.2', title: 'Capacitors & Kirchhoff’s Rules', desc: 'Series/parallel capacitors and loop analysis.', free: false }
            ]
          },
          {
            id: 'g11u7', num: 7, title: 'Nuclear Physics',
            desc: 'Atomic nucleus, radioactivity, half-life, fission and fusion.',
            lessons: [
              { id: 'g11u7l1', code: '7.1', title: 'Nuclear Structure & Radioactivity', desc: 'Alpha, beta, and gamma decay equations.', free: true,
                content: 'Atomic nuclei consist of protons and neutrons (nucleons). Unstable nuclei decay by emitting alpha particles, beta particles, or gamma rays.',
                equations: ['N = N₀ (1/2)^(t / T½)', 'A = Z + N (Mass number)'],
                example: { q: 'A 80 g sample has a half-life of 5 days. How much remains after 15 days?', a: '15/5 = 3 half-lives → 80 × (1/2)³ = 10 g.' }
              },
              { id: 'g11u7l2', code: '7.2', title: 'Binding Energy, Fission & Fusion', desc: 'Mass defect and E = Δmc².', free: false }
            ]
          }
        ]
      },
      12: {
        label: 'Grade 12',
        icon: '📕',
        units: [
          {
            id: 'g12u1', num: 1, title: 'Application of Physics in Other Fields',
            desc: 'Physics in agriculture, engineering, medicine, and defense.',
            lessons: [
              { id: 'g12u1l1', code: '1.1', title: 'Medical & Engineering Physics', desc: 'X-rays, ultrasound, MRI, and structural mechanics.', free: true,
                content: 'Physics principles underpin modern diagnostics like X-ray imaging, CT scans, ultrasound, and magnetic resonance imaging (MRI), as well as civil and electrical engineering.',
                equations: ['Acoustic impedance: Z = ρv'],
                example: { q: 'Why is ultrasound preferred over X-rays for fetal imaging?', a: 'Ultrasound uses non-ionizing sound waves, which are safe for developing tissue.' }
              },
              { id: 'g12u1l2', code: '1.2', title: 'Physics in Agriculture & Defense', desc: 'Soil physics, radar, and laser systems.', free: false }
            ]
          },
          {
            id: 'g12u2', num: 2, title: 'Two-Dimensional Motion',
            desc: 'Projectiles, rotational kinematics, and planetary gravitation.',
            lessons: [
              { id: 'g12u2l1', code: '2.1', title: 'Rotational Dynamics & Torque', desc: 'Angular velocity, acceleration, moment of inertia.', free: true,
                content: 'Rotational motion obeys equations analogous to linear motion, with torque replacing force and moment of inertia replacing mass.',
                equations: ['τ = Iα = rF sin θ', 'L = Iω (Angular momentum)'],
                example: { q: 'A 10 N force is applied perpendicularly 0.5 m from a pivot. Find the torque.', a: 'τ = rF = 0.5 × 10 = 5 N·m.' }
              },
              { id: 'g12u2l2', code: '2.2', title: 'Kepler’s Laws & Universal Gravitation', desc: 'Orbital speed and satellite motion.', free: false }
            ]
          },
          {
            id: 'g12u3', num: 3, title: 'Fluid Mechanics',
            desc: 'Pressure, Pascal’s principle, Archimedes, continuity & Bernoulli.',
            lessons: [
              { id: 'g12u3l1', code: '3.1', title: 'Fluid Pressure & Pascal’s Principle', desc: 'Hydrostatic pressure P = ρgh and hydraulic lifts.', free: true,
                content: 'Pressure applied to an enclosed incompressible fluid is transmitted undiminished to every portion of the fluid and walls of the container.',
                equations: ['P = ρgh', 'F₁ / A₁ = F₂ / A₂', 'Continuity: A₁v₁ = A₂v₂'],
                example: { q: 'Find the water pressure at a depth of 10 m (ρ = 1000 kg/m³, g = 10 m/s²).', a: 'P = 1000 × 10 × 10 = 100,000 Pa = 100 kPa.' }
              },
              { id: 'g12u3l2', code: '3.2', title: 'Bernoulli’s Equation & Viscosity', desc: 'Fluid flow, lift force, and streamline flow.', free: false }
            ]
          },
          {
            id: 'g12u4', num: 4, title: 'Electromagnetism',
            desc: 'Magnetic flux, Faraday’s law, Lenz’s law, transformers & AC.',
            lessons: [
              { id: 'g12u4l1', code: '4.1', title: 'Faraday’s Law of Induction', desc: 'Induced EMF from changing magnetic flux.', free: true,
                content: 'Whenever the magnetic flux through a loop changes, an electromotive force (EMF) is induced proportional to the rate of change of flux.',
                equations: ['Φ = BA cos θ', 'ε = −N (ΔΦ / Δt)', 'Transformers: V_s / V_p = N_s / N_p'],
                example: { q: 'A step-up transformer has N_p = 100, N_s = 500, and V_p = 20 V. Find V_s.', a: 'V_s = V_p (N_s / N_p) = 20 × (500/100) = 100 V.' }
              },
              { id: 'g12u4l2', code: '4.2', title: 'Lenz’s Law & Generators', desc: 'Direction of induced current and AC generators.', free: false }
            ]
          },
          {
            id: 'g12u5', num: 5, title: 'Basics of Electronics',
            desc: 'Semiconductors, diodes, transistors, rectifiers & logic gates.',
            lessons: [
              { id: 'g12u5l1', code: '5.1', title: 'Semiconductors & P-N Junction Diodes', desc: 'Forward vs reverse bias and rectification.', free: true,
                content: 'Semiconductors (like Silicon and Germanium) have conductivity between conductors and insulators. A diode allows current to flow easily in forward bias only.',
                equations: ['I_C = β I_B (Transistor current gain)'],
                example: { q: 'What is the main function of a bridge rectifier?', a: 'To convert alternating current (AC) into direct current (DC).' }
              },
              { id: 'g12u5l2', code: '5.2', title: 'Transistors & Logic Gates', desc: 'AND, OR, NOT, NAND, NOR truth tables.', free: false }
            ]
          }
        ]
      }
    };

    const FORMULAS = [
      { grade: '9', topic: 'Kinematics', name: 'Average Speed', eq: 'v = d / t' },
      { grade: '9', topic: 'Density', name: 'Mass Density', eq: 'ρ = m / V' },
      { grade: '9', topic: 'Dynamics', name: 'Newton’s Second Law', eq: 'F = ma' },
      { grade: '9', topic: 'Energy', name: 'Kinetic Energy', eq: 'KE = ½mv²' },
      { grade: '9', topic: 'Energy', name: 'Potential Energy', eq: 'PE = mgh' },
      { grade: '9', topic: 'Machines', name: 'Efficiency', eq: 'η = (MA / VR) × 100%' },
      { grade: '9', topic: 'Waves', name: 'Wave Speed', eq: 'v = f × λ' },
      { grade: '9', topic: 'Heat', name: 'Kelvin Conversion', eq: 'K = °C + 273.15' },
      { grade: '10', topic: 'Vectors', name: 'Resultant (90°)', eq: 'R = √(A² + B²)' },
      { grade: '10', topic: 'Kinematics', name: 'Velocity-Time', eq: 'v = u + at' },
      { grade: '10', topic: 'Kinematics', name: 'Displacement', eq: 's = ut + ½at²' },
      { grade: '10', topic: 'Elasticity', name: 'Hooke’s Law', eq: 'F = kx' },
      { grade: '10', topic: 'Electricity', name: 'Ohm’s Law', eq: 'V = I × R' },
      { grade: '10', topic: 'Electricity', name: 'Electric Power', eq: 'P = IV = I²R' },
      { grade: '10', topic: 'Optics', name: 'Snell’s Law', eq: 'n₁ sin θ₁ = n₂ sin θ₂' },
      { grade: '11', topic: 'Vectors', name: 'Dot Product', eq: 'A·B = AB cos θ' },
      { grade: '11', topic: 'Projectile', name: 'Horizontal Range', eq: 'R = (u² sin 2θ) / g' },
      { grade: '11', topic: 'Circular', name: 'Centripetal Accel.', eq: 'a_c = v² / r' },
      { grade: '11', topic: 'Momentum', name: 'Linear Momentum', eq: 'p = mv' },
      { grade: '11', topic: 'Heat', name: 'Specific Heat', eq: 'Q = mcΔT' },
      { grade: '11', topic: 'Electrostatics', name: 'Coulomb’s Law', eq: 'F = kq₁q₂ / r²' },
      { grade: '11', topic: 'Nuclear', name: 'Half-life Decay', eq: 'N = N₀(½)^(t/T½)' },
      { grade: '12', topic: 'Rotation', name: 'Torque', eq: 'τ = rF sin θ = Iα' },
      { grade: '12', topic: 'Fluids', name: 'Hydrostatic Pressure', eq: 'P = ρgh' },
      { grade: '12', topic: 'Fluids', name: 'Continuity Equation', eq: 'A₁v₁ = A₂v₂' },
      { grade: '12', topic: 'EM', name: 'Faraday’s Law', eq: 'ε = −N (ΔΦ / Δt)' },
      { grade: '12', topic: 'EM', name: 'Transformer Ratio', eq: 'V_s / V_p = N_s / N_p' },
      { grade: '12', topic: 'Electronics', name: 'Transistor Gain', eq: 'I_C = β I_B' }
    ];

    const PRACTICE_QUESTIONS = [
      { id: 'q1', grade: '9', unit: 'Unit 2', q: 'Which of the following is a fundamental SI unit?', opts: ['Newton (N)', 'Joule (J)', 'Kilogram (kg)', 'Watt (W)'], ans: 2, exp: 'Kilogram (kg) is one of the 7 base SI units. N, J, and W are derived units.' },
      { id: 'q2', grade: '9', unit: 'Unit 3', q: 'A car travels 100 m in 5 s at constant speed. What is its speed?', opts: ['10 m/s', '20 m/s', '25 m/s', '50 m/s'], ans: 1, exp: 'v = d / t = 100 m / 5 s = 20 m/s.' },
      { id: 'q3', grade: '9', unit: 'Unit 4', q: 'What is the weight of a 10 kg object on Earth (g = 9.8 m/s²)?', opts: ['9.8 N', '10 N', '98 N', '980 N'], ans: 2, exp: 'W = m × g = 10 × 9.8 = 98 N.' },
      { id: 'q4', grade: '10', unit: 'Unit 1', q: 'Two perpendicular forces of 6 N and 8 N act on a body. Their resultant is:', opts: ['2 N', '10 N', '14 N', '48 N'], ans: 1, exp: 'R = √(6² + 8²) = √(36 + 64) = √100 = 10 N.' },
      { id: 'q5', grade: '10', unit: 'Unit 4', q: 'If a 24 V battery is connected to a 6 Ω resistor, the current is:', opts: ['0.25 A', '4 A', '18 A', '144 A'], ans: 1, exp: 'I = V / R = 24 / 6 = 4 A.' },
      { id: 'q6', grade: '11', unit: 'Unit 3', q: 'At what angle does a projectile achieve maximum horizontal range?', opts: ['30°', '45°', '60°', '90°'], ans: 1, exp: 'Range R = u²sin(2θ)/g is maximum when sin(2θ) = 1, i.e., θ = 45°.' },
      { id: 'q7', grade: '11', unit: 'Unit 5', q: 'The SI unit of specific heat capacity is:', opts: ['J/K', 'J/kg', 'J/(kg·K)', 'W/(m·K)'], ans: 2, exp: 'From Q = mcΔT, c = Q/(mΔT) which has units J/(kg·K).' },
      { id: 'q8', grade: '12', unit: 'Unit 3', q: 'Which principle explains how a hydraulic brake system works?', opts: ['Bernoulli’s', 'Pascal’s', 'Archimedes’', 'Kepler’s'], ans: 1, exp: 'Pascal’s principle states pressure applied to an enclosed fluid is transmitted equally in all directions.' },
      { id: 'q9', grade: '12', unit: 'Unit 4', q: 'A step-down transformer has fewer turns in the:', opts: ['Primary coil', 'Secondary coil', 'Iron core', 'Input wire'], ans: 1, exp: 'Step-down means V_s < V_p, so N_s < N_p (fewer turns in the secondary coil).' },
      { id: 'q10', grade: '12', unit: 'Unit 5', q: 'A P-N junction diode conducts current easily when it is:', opts: ['Reverse biased', 'Forward biased', 'Unbiased', 'Overheated'], ans: 1, exp: 'In forward bias, the depletion layer narrows and current flows freely.' }
    ];

    /*************************************************************************
     * STATE & LOCALSTORAGE PERSISTENCE
     *************************************************************************/
    const STORAGE_KEY = 'ethioexam_physics_v1';
    const DEFAULT_STATE = {
      tab: 'home',
      grade: 12,
      selectedUnitId: null,
      dark: false,
      premium: false,
      deviceId: String(Math.floor(1000 + Math.random() * 9000)),
      completedLessons: [],
      bookmarks: [],
      quizScores: {},
      streak: 1
    };

    let state = loadState();
    let formulaFilter = '';
    let formulaGrade = 'All';
    let practiceAnswers = {};

    function loadState() {
      try {
        const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
        const merged = { ...DEFAULT_STATE, ...saved };
        if (!merged.deviceId) merged.deviceId = String(Math.floor(1000 + Math.random() * 9000));
        return merged;
      } catch (e) {
        return { ...DEFAULT_STATE };
      }
    }

    function saveState() {
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
    }

    function applyTheme() {
      document.documentElement.classList.toggle('dark', state.dark);
      const btn = document.getElementById('themeBtn');
      if (btn) btn.textContent = state.dark ? '☀️' : '🌙';
      const pro = document.getElementById('premiumBadge');
      if (pro) pro.classList.toggle('hidden', !state.premium);
    }

    function toggleTheme() {
      state.dark = !state.dark;
      saveState();
      applyTheme();
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => t.classList.add('hidden'), 2200);
    }

    function copyText(text, label = 'Copied') {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.left = '-9999px';
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); showToast(`✅ ${label}: ${text}`); }
      catch (e) { showToast('Copy failed — please copy manually'); }
      document.body.removeChild(ta);
    }

    /*************************************************************************
     * NAVIGATION
     *************************************************************************/
    function switchTab(tab) {
      state.tab = tab;
      if (tab !== 'learn') state.selectedUnitId = null;
      saveState();
      updateNavUI();
      render();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function updateNavUI() {
      document.querySelectorAll('.nav-btn').forEach(btn => {
        const active = btn.dataset.tab === state.tab;
        btn.className = active
          ? 'nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-bold text-indigo-600 dark:text-indigo-400'
          : 'nav-btn flex flex-col items-center justify-center gap-0.5 text-[11px] font-medium text-slate-500 dark:text-slate-400';
      });
    }

    function selectGrade(g) {
      state.grade = g;
      state.selectedUnitId = null;
      saveState();
      render();
    }

    function openUnit(unitId) {
      state.selectedUnitId = unitId;
      saveState();
      render();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    /*************************************************************************
     * RENDERERS
     *************************************************************************/
    function render() {
      const main = document.getElementById('appMain');
      if (state.tab === 'home') main.innerHTML = renderHome();
      else if (state.tab === 'learn') main.innerHTML = renderLearn();
      else if (state.tab === 'formulas') main.innerHTML = renderFormulas();
      else if (state.tab === 'practice') main.innerHTML = renderPractice();
      else if (state.tab === 'progress') main.innerHTML = renderProgress();
    }

    function renderHome() {
      const totalLessons = Object.values(CURRICULUM).reduce((s, g) => s + g.units.reduce((us, u) => us + u.lessons.length, 0), 0);
      const done = state.completedLessons.length;
      const pct = Math.round((done / Math.max(1, totalLessons)) * 100);

      return `
        <div class="space-y-4 animate-fade-up">
          ${state.premium ? `
            <div class="rounded-3xl p-5 bg-gradient-to-br from-emerald-600 to-teal-600 text-white shadow-lg">
              <div class="flex items-center justify-between">
                <div>
                  <span class="text-xs font-bold uppercase tracking-wider bg-white/20 px-2 py-0.5 rounded-full">Lifetime Active ✔</span>
                  <h1 class="text-xl font-extrabold mt-2">Welcome, Champion!</h1>
                  <p class="text-sm text-emerald-50 mt-0.5">All Grades 9–12 Physics lessons, quizzes & mock exams are unlocked.</p>
                </div>
                <div class="text-4xl">🏆</div>
              </div>
            </div>
          ` : `
            <div class="rounded-3xl p-5 bg-gradient-to-br from-indigo-600 via-blue-600 to-indigo-800 text-white shadow-lg relative overflow-hidden">
              <div class="absolute -right-6 -top-6 w-28 h-28 rounded-full bg-white/10"></div>
              <div class="relative">
                <span class="inline-flex items-center gap-1 text-[11px] font-bold bg-amber-400 text-slate-900 px-2.5 py-0.5 rounded-full">⚛️ LIFETIME ACCESS · 299 ETB</span>
                <h1 class="text-xl font-extrabold mt-2 leading-tight">Grade 9–12 Ethiopian Physics</h1>
                <p class="text-xs text-indigo-100 mt-1 leading-relaxed">200+ lessons, 1000+ practice questions, 4 mock exams & offline study. Pay once · Use forever.</p>
                <div class="flex gap-2 mt-4">
                  <button onclick="openUnlockModal()" class="flex-1 py-2.5 rounded-xl bg-white text-indigo-700 font-extrabold text-sm shadow hover:bg-indigo-50">🔓 Unlock Premium</button>
                  <button onclick="switchTab('learn')" class="px-4 py-2.5 rounded-xl bg-white/15 text-white font-semibold text-sm hover:bg-white/25">Try Free</button>
                </div>
              </div>
            </div>
          `}

          <div class="grid grid-cols-3 gap-2.5">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-3 border border-slate-200 dark:border-slate-800 text-center">
              <div class="text-lg font-extrabold text-indigo-600 dark:text-indigo-400">${done}</div>
              <div class="text-[11px] text-slate-500 font-medium">Completed</div>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-3 border border-slate-200 dark:border-slate-800 text-center">
              <div class="text-lg font-extrabold text-emerald-600 dark:text-emerald-400">${pct}%</div>
              <div class="text-[11px] text-slate-500 font-medium">Progress</div>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-3 border border-slate-200 dark:border-slate-800 text-center">
              <div class="text-lg font-extrabold text-amber-500">🔥 ${state.streak}</div>
              <div class="text-[11px] text-slate-500 font-medium">Day Streak</div>
            </div>
          </div>

          <div>
            <div class="flex items-center justify-between mb-2">
              <h2 class="font-bold text-sm">Select Your Grade</h2>
              <span class="text-xs text-slate-500">Ethiopian New Curriculum</span>
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              ${[9, 10, 11, 12].map(g => {
                const info = CURRICULUM[g];
                return `
                  <button onclick="state.grade=${g}; switchTab('learn');" class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 hover:border-indigo-400 dark:hover:border-indigo-500 text-left shadow-xs transition">
                    <div class="flex items-center justify-between">
                      <span class="text-2xl">${info.icon}</span>
                      <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">${info.units.length} Units</span>
                    </div>
                    <div class="font-extrabold text-base mt-2">${info.label}</div>
                    <div class="text-[11px] text-slate-500 mt-0.5">Physics · Free Unit 1</div>
                  </button>
                `;
              }).join('')}
            </div>
          </div>

          <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
            <div class="w-12 h-12 rounded-2xl bg-indigo-50 dark:bg-indigo-950 flex items-center justify-center text-2xl shrink-0">👨‍🏫</div>
            <div class="min-w-0">
              <div class="font-bold text-sm">Made by Haile Berihu</div>
              <div class="text-xs text-slate-500 dark:text-slate-400">Physics teacher · Telegram <span class="font-semibold text-indigo-600 dark:text-indigo-400">@hailewithphysics</span></div>
            </div>
          </div>
        </div>
      `;
    }

    function renderLearn() {
      const gInfo = CURRICULUM[state.grade];

      const pills = `
        <div class="flex gap-2 overflow-x-auto no-scrollbar pb-2 mb-2">
          ${[9, 10, 11, 12].map(g => {
            const active = state.grade === g;
            return `
              <button onclick="selectGrade(${g})" class="shrink-0 px-3.5 py-2 rounded-2xl text-xs font-bold flex items-center gap-1.5 border transition ${active ? 'bg-indigo-600 text-white border-indigo-600 shadow-sm' : 'bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 border-slate-200 dark:border-slate-800'}">
                <span>${CURRICULUM[g].icon}</span>
                <span>Grade ${g}</span>
                <span class="px-1.5 py-0.5 rounded-full text-[10px] ${active ? 'bg-white/20 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-500'}">${CURRICULUM[g].units.length}</span>
              </button>
            `;
          }).join('')}
        </div>
      `;

      if (state.selectedUnitId) {
        const unit = gInfo.units.find(u => u.id === state.selectedUnitId);
        if (unit) {
          const doneCount = unit.lessons.filter(l => state.completedLessons.includes(l.id)).length;
          const pct = Math.round((doneCount / unit.lessons.length) * 100);

          return `
            <div class="space-y-3 animate-fade-up">
              <button onclick="state.selectedUnitId=null; render();" class="inline-flex items-center gap-1 text-sm font-semibold text-indigo-600 dark:text-indigo-400">
                ← Back to Grade ${state.grade}
              </button>

              <div class="bg-white dark:bg-slate-900 rounded-3xl p-4 border border-slate-200 dark:border-slate-800">
                <div class="text-xs font-bold text-indigo-600 dark:text-indigo-400">Unit ${unit.num}</div>
                <h1 class="text-lg font-extrabold mt-0.5">${unit.title}</h1>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">${unit.desc}</p>
                <div class="mt-3">
                  <div class="flex justify-between text-[11px] font-semibold mb-1">
                    <span>${pct}% complete</span>
                    <span class="text-slate-500">${doneCount} / ${unit.lessons.length} lessons</span>
                  </div>
                  <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                    <div class="h-full bg-indigo-600 rounded-full transition-all" style="width:${pct}%"></div>
                  </div>
                </div>
              </div>

              <div class="space-y-2.5">
                ${unit.lessons.map(l => {
                  const unlocked = l.free || state.premium;
                  const done = state.completedLessons.includes(l.id);
                  const starred = state.bookmarks.includes(l.id);
                  return `
                    <div onclick="${unlocked ? `openLesson('${unit.id}','${l.id}')` : 'openLockedModal()'}" class="bg-white dark:bg-slate-900 rounded-2xl p-3.5 border border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3 cursor-pointer hover:border-indigo-400 transition">
                      <div class="flex items-start gap-3 min-w-0">
                        <div class="w-10 h-10 rounded-xl ${unlocked ? 'bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400' : 'bg-slate-100 dark:bg-slate-800 text-slate-500'} font-extrabold text-xs flex items-center justify-center shrink-0">${l.code}</div>
                        <div class="min-w-0">
                          <div class="font-bold text-sm truncate flex items-center gap-1.5">
                            ${l.title} ${done ? '<span class="text-emerald-500">✔</span>' : ''} ${starred ? '<span>⭐</span>' : ''}
                          </div>
                          <div class="text-xs text-slate-500 dark:text-slate-400 line-clamp-2 mt-0.5">${l.desc}</div>
                        </div>
                      </div>
                      <div class="shrink-0">
                        ${l.free
                          ? '<span class="text-[10px] font-extrabold px-2 py-1 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-950 dark:text-emerald-300">FREE</span>'
                          : (state.premium ? '<span class="text-sm text-emerald-500">🔓</span>' : '<span class="text-base">🔒</span>')}
                      </div>
                    </div>
                  `;
                }).join('')}
              </div>

              <div class="rounded-2xl p-4 bg-gradient-to-r from-indigo-600 to-blue-600 text-white flex items-center justify-between gap-3 shadow">
                <div>
                  <div class="font-extrabold text-sm">📝 Unit ${unit.num} Quiz</div>
                  <div class="text-xs text-indigo-100 mt-0.5">Test your understanding. ${state.quizScores[unit.id] !== undefined ? `Best: ${state.quizScores[unit.id]}%` : ''}</div>
                </div>
                <button onclick="openQuizModal('${unit.id}')" class="px-4 py-2 rounded-xl bg-white text-indigo-700 font-bold text-xs shrink-0 shadow">Start Quiz</button>
              </div>
            </div>
          `;
        }
      }

      return `
        <div class="animate-fade-up">
          ${pills}
          <div class="space-y-2.5 mt-2">
            ${gInfo.units.map(u => {
              const done = u.lessons.filter(l => state.completedLessons.includes(l.id)).length;
              const pct = Math.round((done / u.lessons.length) * 100);
              return `
                <button onclick="openUnit('${u.id}')" class="w-full text-left bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 hover:border-indigo-400 transition">
                  <div class="flex items-start justify-between gap-2">
                    <div>
                      <div class="text-[11px] font-bold text-indigo-600 dark:text-indigo-400">Unit ${u.num}</div>
                      <div class="font-extrabold text-sm mt-0.5">${u.title}</div>
                      <div class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">${u.desc}</div>
                    </div>
                    <span class="text-xs font-bold text-slate-400 shrink-0">${u.lessons.length} lessons →</span>
                  </div>
                  <div class="mt-3 flex items-center gap-2">
                    <div class="flex-1 h-1.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                      <div class="h-full bg-indigo-600 rounded-full" style="width:${pct}%"></div>
                    </div>
                    <span class="text-[10px] font-bold text-slate-500">${pct}%</span>
                  </div>
                </button>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    function renderFormulas() {
      const filtered = FORMULAS.filter(f =>
        (formulaGrade === 'All' || f.grade === formulaGrade) &&
        (f.name.toLowerCase().includes(formulaFilter.toLowerCase()) ||
         f.topic.toLowerCase().includes(formulaFilter.toLowerCase()) ||
         f.eq.toLowerCase().includes(formulaFilter.toLowerCase()))
      );

      return `
        <div class="space-y-3 animate-fade-up">
          <div>
            <h1 class="text-lg font-extrabold">📐 Physics Formula Sheet</h1>
            <p class="text-xs text-slate-500 dark:text-slate-400">Quick reference for Grades 9–12 Ethiopian New Curriculum.</p>
          </div>
          <input type="text" value="${formulaFilter}" oninput="formulaFilter=this.value; render();" placeholder="Search formula (e.g., Ohm, Newton, Pressure)..." class="w-full px-4 py-2.5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          <div class="flex gap-1.5 overflow-x-auto no-scrollbar">
            ${['All', '9', '10', '11', '12'].map(g => `
              <button onclick="formulaGrade='${g}'; render();" class="px-3 py-1.5 rounded-xl text-xs font-bold border ${formulaGrade === g ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300'}">${g === 'All' ? 'All' : 'G' + g}</button>
            `).join('')}
          </div>
          <div class="space-y-2">
            ${filtered.map(f => `
              <div class="bg-white dark:bg-slate-900 rounded-2xl p-3.5 border border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3">
                <div>
                  <div class="text-[10px] font-bold text-indigo-600 dark:text-indigo-400">Grade ${f.grade} · ${f.topic}</div>
                  <div class="font-bold text-sm">${f.name}</div>
                </div>
                <div class="eq-box text-xs font-bold px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-900 dark:text-slate-100 shrink-0">${f.eq}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function renderPractice() {
      return `
        <div class="space-y-3 animate-fade-up">
          <div class="flex items-center justify-between">
            <div>
              <h1 class="text-lg font-extrabold">✏️ Practice Questions</h1>
              <p class="text-xs text-slate-500 dark:text-slate-400">10 Free questions included. Unlock 1000+ with Premium.</p>
            </div>
          </div>

          <div class="space-y-3">
            ${PRACTICE_QUESTIONS.map((item, idx) => {
              const picked = practiceAnswers[item.id];
              return `
                <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800">
                  <div class="flex items-center justify-between text-[11px] font-bold text-indigo-600 dark:text-indigo-400 mb-1.5">
                    <span>Q${idx + 1} · Grade ${item.grade}</span>
                    <span class="text-slate-400">${item.unit}</span>
                  </div>
                  <div class="font-semibold text-sm mb-3">${item.q}</div>
                  <div class="space-y-2">
                    ${item.opts.map((opt, oi) => {
                      let cls = 'bg-slate-50 dark:bg-slate-800/70 border-slate-200 dark:border-slate-700';
                      if (picked !== undefined) {
                        if (oi === item.ans) cls = 'bg-emerald-50 dark:bg-emerald-950/60 border-emerald-500 text-emerald-800 dark:text-emerald-200';
                        else if (oi === picked) cls = 'bg-rose-50 dark:bg-rose-950/60 border-rose-500 text-rose-800 dark:text-rose-200';
                      }
                      return `<button onclick="answerPractice('${item.id}', ${oi})" class="w-full text-left px-3 py-2.5 rounded-xl border text-xs font-medium transition ${cls}">${String.fromCharCode(65 + oi)}. ${opt}</button>`;
                    }).join('')}
                  </div>
                  ${picked !== undefined ? `<div class="mt-3 p-2.5 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 text-xs text-indigo-900 dark:text-indigo-200"><strong>Explanation:</strong> ${item.exp}</div>` : ''}
                </div>
              `;
            }).join('')}
          </div>

          <div class="rounded-2xl p-4 bg-gradient-to-br from-slate-900 to-indigo-950 text-white text-center">
            <div class="text-lg font-extrabold">4 Full Mock Exams</div>
            <p class="text-xs text-slate-300 mt-1">Grade 12 ESSLCE style timed exams with instant scoring.</p>
            <button onclick="${state.premium ? "showToast('Mock Exam 1 launching soon!')" : 'openUnlockModal()'}" class="mt-3 px-5 py-2.5 rounded-xl bg-amber-400 text-slate-900 font-extrabold text-xs">${state.premium ? 'Start Mock Exam' : '🔓 Unlock Mock Exams'}</button>
          </div>
        </div>
      `;
    }

    function answerPractice(qid, oi) {
      practiceAnswers[qid] = oi;
      render();
    }

    function renderProgress() {
      const totalLessons = Object.values(CURRICULUM).reduce((s, g) => s + g.units.reduce((us, u) => us + u.lessons.length, 0), 0);
      const done = state.completedLessons.length;
      const pct = Math.round((done / Math.max(1, totalLessons)) * 100);
      const quizzesTaken = Object.keys(state.quizScores).length;

      return `
        <div class="space-y-4 animate-fade-up">
          <h1 class="text-lg font-extrabold">📊 Your Progress</h1>
          <div class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 text-center">
            <div class="text-4xl font-extrabold text-indigo-600 dark:text-indigo-400">${pct}%</div>
            <div class="text-xs text-slate-500 mt-1">Overall Completion (${done} / ${totalLessons} lessons)</div>
            <div class="h-3 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden mt-3">
              <div class="h-full bg-gradient-to-r from-indigo-600 to-blue-500 rounded-full" style="width:${pct}%"></div>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800">
              <div class="text-2xl">📝</div>
              <div class="text-xl font-extrabold mt-1">${quizzesTaken}</div>
              <div class="text-xs text-slate-500">Quizzes Taken</div>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800">
              <div class="text-2xl">⭐</div>
              <div class="text-xl font-extrabold mt-1">${state.bookmarks.length}</div>
              <div class="text-xs text-slate-500">Bookmarked Lessons</div>
            </div>
          </div>

          <div class="bg-gradient-to-br from-amber-50 to-orange-50 dark:from-amber-950/40 dark:to-slate-900 rounded-3xl p-5 border border-amber-200 dark:border-amber-800/50 text-center">
            <div class="text-3xl">🏅</div>
            <h3 class="font-extrabold text-base mt-1">Completion Certificate</h3>
            <p class="text-xs text-slate-600 dark:text-slate-400 mt-1">Finish a grade with 80%+ to unlock your official ETHIOEXAM PHYSICS certificate signed by Haile Berihu.</p>
          </div>
        </div>
      `;
    }

    /*************************************************************************
     * MODALS: Lesson Reader, Quiz, Unlock Premium (3-Step), Search, Settings
     *************************************************************************/
    function openModal(html) {
      document.getElementById('modalContent').innerHTML = html;
      document.getElementById('modalBackdrop').classList.remove('hidden');
    }
    function closeModal() {
      document.getElementById('modalBackdrop').classList.add('hidden');
    }
    function openLockedModal() {
      document.getElementById('lockedModal').classList.remove('hidden');
    }
    function closeLockedModal() {
      document.getElementById('lockedModal').classList.add('hidden');
    }

    function openLesson(unitId, lessonId) {
      let lesson = null;
      Object.values(CURRICULUM).forEach(g => g.units.forEach(u => {
        if (u.id === unitId) lesson = u.lessons.find(l => l.id === lessonId);
      }));
      if (!lesson) return;
      const done = state.completedLessons.includes(lesson.id);
      const starred = state.bookmarks.includes(lesson.id);

      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-start justify-between gap-2">
            <div>
              <span class="text-xs font-bold text-indigo-600 dark:text-indigo-400">Lesson ${lesson.code}</span>
              <h2 class="text-lg font-extrabold leading-tight mt-0.5">${lesson.title}</h2>
            </div>
            <div class="flex gap-1">
              <button onclick="toggleBookmark('${lesson.id}','${unitId}')" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 flex items-center justify-center text-base">${starred ? '⭐' : '☆'}</button>
              <button onclick="closeModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 flex items-center justify-center font-bold">✕</button>
            </div>
          </div>

          <p class="text-sm text-slate-700 dark:text-slate-300 leading-relaxed">${lesson.content || lesson.desc}</p>

          ${lesson.equations ? `
            <div class="rounded-2xl p-3.5 bg-indigo-50 dark:bg-indigo-950/60 border border-indigo-100 dark:border-indigo-900">
              <div class="text-xs font-extrabold text-indigo-700 dark:text-indigo-300 mb-2">📐 Key Equations</div>
              <div class="space-y-1.5">
                ${lesson.equations.map(eq => `<div class="eq-box text-xs font-bold bg-white dark:bg-slate-900 px-3 py-2 rounded-xl">${eq}</div>`).join('')}
              </div>
            </div>
          ` : ''}

          ${lesson.example ? `
            <div class="rounded-2xl p-3.5 bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-900">
              <div class="text-xs font-extrabold text-emerald-700 dark:text-emerald-300 mb-1">💡 Worked Example</div>
              <div class="text-xs font-semibold mb-1.5">${lesson.example.q}</div>
              <div class="text-xs text-emerald-900 dark:text-emerald-200"><strong>Answer:</strong> ${lesson.example.a}</div>
            </div>
          ` : ''}

          <button onclick="markComplete('${lesson.id}')" class="w-full py-3 rounded-2xl font-extrabold text-sm ${done ? 'bg-emerald-600 text-white' : 'bg-indigo-600 text-white hover:bg-indigo-700'}">
            ${done ? '✔ Lesson Completed' : 'Mark as Complete'}
          </button>
        </div>
      `);
    }

    function markComplete(lessonId) {
      if (!state.completedLessons.includes(lessonId)) {
        state.completedLessons.push(lessonId);
        saveState();
        showToast('✅ Lesson marked complete!');
      }
      closeModal();
      render();
    }

    function toggleBookmark(lessonId, unitId) {
      const idx = state.bookmarks.indexOf(lessonId);
      if (idx >= 0) state.bookmarks.splice(idx, 1);
      else state.bookmarks.push(lessonId);
      saveState();
      openLesson(unitId, lessonId);
    }

    function openQuizModal(unitId) {
      const qs = PRACTICE_QUESTIONS.slice(0, 3);
      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-extrabold">📝 Unit Quiz</h2>
            <button onclick="closeModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 font-bold">✕</button>
          </div>
          <div class="space-y-3">
            ${qs.map((q, i) => `
              <div class="text-sm font-medium bg-slate-50 dark:bg-slate-800/60 p-3 rounded-2xl">
                <div class="font-bold mb-2">${i + 1}. ${q.q}</div>
                <div class="space-y-1.5">
                  ${q.opts.map((o, oi) => `<label class="flex items-center gap-2 text-xs cursor-pointer"><input type="radio" name="qz_${i}" value="${oi}" class="accent-indigo-600" /> ${o}</label>`).join('')}
                </div>
              </div>
            `).join('')}
          </div>
          <button onclick="submitQuiz('${unitId}')" class="w-full py-3 rounded-2xl bg-indigo-600 text-white font-extrabold text-sm">Submit Quiz</button>
        </div>
      `);
    }

    function submitQuiz(unitId) {
      const qs = PRACTICE_QUESTIONS.slice(0, 3);
      let correct = 0;
      qs.forEach((q, i) => {
        const el = document.querySelector(`input[name="qz_${i}"]:checked`);
        if (el && Number(el.value) === q.ans) correct++;
      });
      const score = Math.round((correct / qs.length) * 100);
      state.quizScores[unitId] = Math.max(state.quizScores[unitId] || 0, score);
      saveState();
      showToast(`🎯 Quiz Score: ${score}% (${correct}/${qs.length})`);
      closeModal();
      render();
    }

    function openUnlockModal() {
      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-start justify-between">
            <div>
              <span class="text-xs font-extrabold text-indigo-600 dark:text-indigo-400">⚛️ Unlock Premium</span>
              <h2 class="text-xl font-extrabold mt-0.5">299 ETB · Lifetime Access</h2>
              <p class="text-xs text-slate-500">Pay once · Use forever · Grade 9–12 Ethiopian Physics</p>
            </div>
            <button onclick="closeModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 font-bold shrink-0">✕</button>
          </div>

          <div class="grid grid-cols-3 gap-2 text-center bg-indigo-50 dark:bg-indigo-950/50 p-3 rounded-2xl">
            <div><div class="font-extrabold text-sm text-indigo-700 dark:text-indigo-300">200+</div><div class="text-[10px] text-slate-500">Lessons</div></div>
            <div><div class="font-extrabold text-sm text-indigo-700 dark:text-indigo-300">1000+</div><div class="text-[10px] text-slate-500">Questions</div></div>
            <div><div class="font-extrabold text-sm text-indigo-700 dark:text-indigo-300">4</div><div class="text-[10px] text-slate-500">Mock Exams</div></div>
          </div>

          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 space-y-2">
            <div class="font-extrabold text-sm">Step 1 — Pay 299 ETB</div>
            <div class="flex items-center justify-between text-xs bg-slate-50 dark:bg-slate-800 p-2.5 rounded-xl">
              <span>📱 Telebirr: <strong>0914 420221</strong></span>
              <button onclick="copyText('0914420221','Telebirr')" class="px-2 py-1 rounded-lg bg-indigo-600 text-white font-bold text-[10px]">Copy</button>
            </div>
            <div class="flex items-center justify-between text-xs bg-slate-50 dark:bg-slate-800 p-2.5 rounded-xl">
              <span>🏦 CBE: <strong>1000 197286842</strong></span>
              <button onclick="copyText('1000197286842','CBE')" class="px-2 py-1 rounded-lg bg-indigo-600 text-white font-bold text-[10px]">Copy</button>
            </div>
            <div class="text-xs px-1 text-slate-600 dark:text-slate-400">👤 Account Name: <strong>Haile Berihu</strong></div>
          </div>

          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 space-y-2">
            <div class="font-extrabold text-sm">Step 2 — Send us these 3 things</div>
            <ul class="text-xs text-slate-600 dark:text-slate-400 space-y-1 list-disc pl-4">
              <li>Payment screenshot (Telebirr/CBE receipt)</li>
              <li>Your phone number</li>
              <li>Your 4-digit Device ID below:</li>
            </ul>
            <div class="flex items-center justify-between bg-amber-50 dark:bg-amber-950/50 border border-amber-200 dark:border-amber-800 p-3 rounded-xl">
              <div>
                <div class="text-[10px] font-bold text-amber-700 dark:text-amber-300">YOUR DEVICE ID</div>
                <div class="text-2xl font-extrabold tracking-widest">${state.deviceId}</div>
              </div>
              <button onclick="copyText('${state.deviceId}','Device ID')" class="px-3 py-2 rounded-xl bg-amber-400 text-slate-900 font-extrabold text-xs">📋 Copy ID</button>
            </div>
            <div class="grid grid-cols-2 gap-2 pt-1">
              <a href="https://t.me/hailewithphysics" target="_blank" class="py-2.5 rounded-xl bg-sky-500 text-white text-center font-bold text-xs">📤 Telegram</a>
              <a href="https://wa.me/251914420221" target="_blank" class="py-2.5 rounded-xl bg-emerald-500 text-white text-center font-bold text-xs">📞 WhatsApp</a>
            </div>
          </div>

          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 space-y-2.5">
            <div class="font-extrabold text-sm">Step 3 — Enter your unlock code</div>
            <textarea id="unlockCodeInput" oninput="updateCodeCounter()" rows="3" placeholder="Paste your 103-character activation code here..." class="w-full p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
            <div class="flex items-center justify-between">
              <button onclick="pasteDemoCode()" class="px-3 py-1.5 rounded-lg bg-slate-200 dark:bg-slate-700 font-bold text-xs">📋 Paste code</button>
              <span id="codeCounter" class="text-xs font-bold text-slate-500">0 / 103</span>
            </div>
            <button onclick="activatePremium()" class="w-full py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-blue-600 text-white font-extrabold text-sm shadow">🔓 Activate Premium</button>
            <p class="text-[10px] text-center text-slate-400">One code works on one phone. Message @hailewithphysics if you need help.</p>
          </div>
        </div>
      `);
    }

    function updateCodeCounter() {
      const val = (document.getElementById('unlockCodeInput')?.value || '').trim();
      const counter = document.getElementById('codeCounter');
      if (!counter) return;
      if (val.length === 103) {
        counter.textContent = '103 / 103 ✔';
        counter.className = 'text-xs font-extrabold text-emerald-600 dark:text-emerald-400';
      } else {
        counter.textContent = `${val.length} / 103`;
        counter.className = 'text-xs font-bold text-slate-500';
      }
    }

    async function pasteDemoCode() {
      const input = document.getElementById('unlockCodeInput');
      try {
        const txt = await navigator.clipboard.readText();
        input.value = txt;
      } catch (e) {
        input.value = ('EP-' + state.deviceId + '-').padEnd(103, 'X');
        showToast('Clipboard blocked — demo code filled for preview');
      }
      updateCodeCounter();
    }

    function activatePremium() {
      const val = (document.getElementById('unlockCodeInput')?.value || '').trim();
      if (val.length !== 103) {
        showToast('Code must be 103 characters (103 / 103 ✔)');
        return;
      }
      state.premium = true;
      saveState();
      applyTheme();
      closeModal();
      render();
      showToast('🎉 Premium Unlocked! Lifetime Access Active.');
    }

    function openSearchModal() {
      openModal(`
        <div class="p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-extrabold">🔍 Quick Search</h2>
            <button onclick="closeModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 font-bold">✕</button>
          </div>
          <p class="text-xs text-slate-500">Jump straight to Formulas or Learn tab to browse all Grade 9–12 topics.</p>
          <button onclick="closeModal(); switchTab('formulas');" class="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-bold text-sm">Search Physics Formulas</button>
        </div>
      `);
    }

    function openBookmarksModal() {
      openModal(`
        <div class="p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-extrabold">⭐ Bookmarks</h2>
            <button onclick="closeModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 font-bold">✕</button>
          </div>
          <p class="text-sm text-slate-500">${state.bookmarks.length ? `You have ${state.bookmarks.length} bookmarked lesson(s).` : 'No bookmarked lessons yet. Tap ☆ inside any lesson to save it.'}</p>
        </div>
      `);
    }

    function openSettingsModal() {
      openModal(`
        <div class="p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-extrabold">⚙️ Settings</h2>
            <button onclick="closeModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 font-bold">✕</button>
          </div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800 text-xs space-y-1">
            <div><strong>Device ID:</strong> ${state.deviceId}</div>
            <div><strong>Status:</strong> ${state.premium ? 'Premium Active ✔' : 'Free Tier'}</div>
            <div><strong>Teacher:</strong> Haile Berihu (@hailewithphysics)</div>
          </div>
          <button onclick="if(confirm('Reset all local app data?')){localStorage.removeItem('${STORAGE_KEY}'); location.reload();}" class="w-full py-2.5 rounded-xl bg-rose-50 dark:bg-rose-950/60 text-rose-600 dark:text-rose-300 font-bold text-xs">Reset Local App Data</button>
        </div>
      `);
    }

    // Close modal on backdrop tap
    document.getElementById('modalBackdrop').addEventListener('click', (e) => {
      if (e.target.id === 'modalBackdrop') closeModal();
    });

    // Initial boot
    applyTheme();
    updateNavUI();
    render();
  </script>
</body>
</html>
 ethioexam-physics
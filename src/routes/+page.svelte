<!-- File: src/routes/+page.svelte -->
<script lang="ts">
  let nama: string = "Richard Sutanto";
</script>

<div class="min-h-screen bg-gray-100 flex">
  <!-- Sidebar -->
  <aside class="w-64 bg-white shadow-xl hidden md:flex flex-col">
    <div class="p-6 border-b">
      <img src="/image.png" alt="Logo" class="w-[90px] h-[90px] object-contain" />
      <h1 class="text-2xl font-bold text-blue-600">CapoLMS</h1>
      <p class="text-sm text-gray-500 mt-1">Jadi Ekor bukan Kepala wuha</p>
    </div>
    <!-- Profile Section -->
<div class="p-6 border-b">
  <div class="flex items-center gap-3">
    <img 
      src="/profile.png" 
      alt="Profile" 
      class="w-12 h-12 rounded-full object-cover border-2 border-blue-500"
    />

    <div>
      <p class="font-semibold text-gray-800">Emperor Richard</p>
      <p class="text-sm text-gray-500">Siswa</p>
    </div>
  </div>
</div>

    <nav class="flex-1 p-4 space-y-2">
      <!-- Dashboard -->
      <a href="#" class="flex items-center gap-3 px-4 py-2 rounded-xl bg-blue-50 text-blue-600 font-medium">
        <span>📊</span>
        Dashboard
      </a>

      <!-- Kelas -->
      <a href="#" class="flex items-center gap-3 px-4 py-2 rounded-xl hover:bg-gray-100">
        <span>🏫</span>
        Kelas
      </a>

      <!-- Tugas -->
      <a href="#" class="flex items-center gap-3 px-4 py-2 rounded-xl hover:bg-gray-100">
        <span>📝</span>
        Tugas
      </a>

      <!-- Jadwal -->
      <a href="#" class="flex items-center gap-3 px-4 py-2 rounded-xl hover:bg-gray-100">
        <span>📅</span>
        Jadwal
      </a>

      <!-- Pengaturan -->
      <a href="#" class="flex items-center gap-3 px-4 py-2 rounded-xl hover:bg-gray-100">
        <span>⚙️</span>
        Pengaturan
      </a>
    </nav>

    <div class="p-4 border-t text-sm text-gray-500">
      Login sebagai <br />
      <span class="font-semibold text-gray-700">{nama}</span>
    </div>
  </aside>

  <!-- Main Content -->
   
  <main class="flex-1 p-8">
    <!-- Header -->
    <div class="mb-8">
      <h2 class="text-3xl font-bold">
      Hi, {nama.toUpperCase()}
     </h2>
      <p class="text-gray-500 mt-1">Selamat datang di aplikasi pintar CapoLMS!</p>
    </div>

    <!-- Statistik Tengah -->
  <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-6">

  <!-- Kartu Tugas -->
  <div class="bg-white p-6 rounded-xl shadow-md">
    <h3 class="text-3xl font-bold text-blue-700">12</h3>
    <p class="text-gray-500 mb-4">Total Tugas</p>

    <div class="space-y-2 text-sm">
      <p class="text-green-600 font-medium"> Belum Mengikuti: 8</p>
      <p class="text-green-600 font-medium"> Sudah Mengikuti: 8</p>
      <p class="text-red-500 font-medium"> Kedaluwarsa: 2</p>
    </div>
  </div>

  <!-- Kartu Ulangan / Kuis -->
  <div class="bg-white p-6 rounded-xl shadow-md">
    <h3 class="text-3xl font-bold text-blue-700">6</h3>
    <p class="text-gray-500 mb-4">Total Ulangan / Kuis</p>

    <div class="space-y-2 text-sm">
    <p class="text-green-600 font-medium"> Belum Mengikuti: 8</p>
      <p class="text-green-600 font-medium">Sudah Mengikuti: 4</p>
      <p class="text-red-500 font-medium"> Kedaluwarsa: 1</p>
    </div>
  </div>

  <!-- Kartu Materi -->
  <div class="bg-white p-6 rounded-xl shadow-md">
    <h3 class="text-3xl font-bold text-blue-700">20</h3>
    <p class="text-gray-500 mb-4">Total Materi</p>

    <div class="space-y-2 text-sm">
    <p class="text-green-600 font-medium"> Belum Mengikuti: 8</p>
      <p class="text-green-600 font-medium"> Sudah Dibaca: 15</p>
      <p class="text-red-500 font-medium"> Belum Dibuka: 5</p>
    </div>
  </div>

</div>

    <!-- Jadwal Section -->
    <div class="mt-10 bg-white p-6 rounded-2xl shadow-md">
      <h3 class="text-xl font-semibold mb-4">Jadwal Minggu Ini</h3>

      <div class="space-y-4">
        <div class="flex justify-between items-center border-b pb-2">
          <div>
            <p class="font-medium">Tugas Matematika</p>
            <p class="text-sm text-gray-500">Bab Trigonometri</p>
          </div>
          <span class="text-sm font-semibold text-red-500">Jumat</span>
        </div>

        <div class="flex justify-between items-center border-b pb-2">
          <div>
            <p class="font-medium">Ulangan Fisika</p>
            <p class="text-sm text-gray-500">Hukum Newton</p>
          </div>
          <span class="text-sm font-semibold text-yellow-500">Senin</span>
        </div>

        <div class="flex justify-between items-center">
          <div>
            <p class="font-medium">Materi Baru</p>
            <p class="text-sm text-gray-500">Video Binomial</p>
          </div>
          <span class="text-sm font-semibold text-green-500">Tersedia</span>
        </div>
      </div>
    </div>
  </main>
</div>
import { useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Checkbox } from "@/components/ui/checkbox";
import { motion } from "framer-motion";

export default function WbsPortal() {
  const [submitted, setSubmitted] = useState(false);
  const [isAdmin, setIsAdmin] = useState(false);
  const [loggedIn, setLoggedIn] = useState(false);

  // Dummy data laporan untuk dashboard
  const laporanList = [
    { id: 'WBS-001/2025', pelapor: 'Anonim', pelanggaran: 'Kecurangan', status: 'Diverifikasi' },
    { id: 'WBS-002/2025', pelapor: 'Ayu S.', pelanggaran: 'Etika Kerja', status: 'Dalam Investigasi' },
    { id: 'WBS-003/2025', pelapor: 'Anonim', pelanggaran: 'Korupsi', status: 'Selesai' }
  ];

  if (isAdmin && loggedIn) {
    return (
      <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} className="p-6 max-w-5xl mx-auto">
        <Card className="shadow-lg border rounded-2xl">
          <CardHeader>
            <CardTitle className="text-2xl font-bold text-center text-blue-700">Dashboard WBS Admin</CardTitle>
          </CardHeader>
          <CardContent>
            <table className="w-full border-collapse border text-sm">
              <thead>
                <tr className="bg-blue-100 text-left">
                  <th className="p-2 border">Nomor Laporan</th>
                  <th className="p-2 border">Pelapor</th>
                  <th className="p-2 border">Jenis Pelanggaran</th>
                  <th className="p-2 border">Status</th>
                  <th className="p-2 border">Aksi</th>
                </tr>
              </thead>
              <tbody>
                {laporanList.map((item) => (
                  <tr key={item.id} className="hover:bg-gray-50">
                    <td className="p-2 border">{item.id}</td>
                    <td className="p-2 border">{item.pelapor}</td>
                    <td className="p-2 border">{item.pelanggaran}</td>
                    <td className="p-2 border">{item.status}</td>
                    <td className="p-2 border text-center">
                      <Button size="sm" variant="outline">Detail</Button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            <div className="text-center mt-6">
              <Button onClick={() => setLoggedIn(false)} className="bg-red-600 hover:bg-red-700 text-white">Logout</Button>
            </div>
          </CardContent>
        </Card>
      </motion.div>
    );
  }

  if (isAdmin && !loggedIn) {
    return (
      <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} className="flex flex-col items-center justify-center h-screen">
        <Card className="p-8 max-w-md">
          <CardHeader>
            <CardTitle className="text-xl text-center font-semibold text-blue-700">Login Admin WBS</CardTitle>
          </CardHeader>
          <CardContent className="space-y-4">
            <Input placeholder="Username" />
            <Input type="password" placeholder="Password" />
            <Button className="w-full bg-blue-700 hover:bg-blue-800 text-white" onClick={() => setLoggedIn(true)}>Masuk</Button>
            <Button variant="ghost" className="w-full" onClick={() => setIsAdmin(false)}>Kembali ke Halaman Pelapor</Button>
          </CardContent>
        </Card>
      </motion.div>
    );
  }

  if (submitted) {
    return (
      <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} className="flex flex-col items-center justify-center h-screen">
        <Card className="max-w-md text-center p-8">
          <CardHeader>
            <CardTitle className="text-xl font-semibold text-green-600">Laporan Berhasil Dikirim</CardTitle>
          </CardHeader>
          <CardContent>
            <p>Terima kasih telah mengirimkan laporan Anda. Tim WBS akan menindaklanjuti laporan ini sesuai prosedur.</p>
            <Button className="mt-4" onClick={() => setSubmitted(false)}>Kirim Laporan Baru</Button>
          </CardContent>
        </Card>
      </motion.div>
    );
  }

  return (
    <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} className="p-6 max-w-3xl mx-auto">
      <div className="flex justify-between mb-4">
        <h1 className="text-xl font-bold text-blue-700">Portal Pelaporan Whistleblowing (WBS)</h1>
        <Button variant="outline" onClick={() => setIsAdmin(true)}>Login Admin</Button>
      </div>
      <Card className="shadow-lg border rounded-2xl">
        <CardHeader>
          <CardTitle className="text-2xl font-bold text-center text-blue-700">Formulir Pelaporan</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="font-semibold">Nama Pelapor (Opsional)</label>
              <Input placeholder="Boleh dikosongkan jika anonim" />
            </div>
            <div>
              <label className="font-semibold">Kontak Pelapor</label>
              <Input placeholder="Email / Nomor HP (opsional)" />
            </div>
            <div>
              <label className="font-semibold">Pihak Terlapor</label>
              <Input placeholder="Nama & Jabatan Terlapor" />
            </div>
            <div>
              <label className="font-semibold">Jenis Pelanggaran</label>
              <select className="border rounded-md p-2 w-full">
                <option>Kecurangan / Fraud</option>
                <option>Penyalahgunaan Wewenang</option>
                <option>Pelanggaran Etika / Kode Perilaku</option>
                <option>Korupsi / Gratifikasi</option>
                <option>Lainnya</option>
              </select>
            </div>
          </div>

          <div className="mt-4">
            <label className="font-semibold">Kronologi Kejadian</label>
            <Textarea placeholder="Jelaskan kronologi kejadian secara lengkap..." className="min-h-[120px]" />
          </div>

          <div className="mt-4">
            <label className="font-semibold">Bukti Pendukung (Opsional)</label>
            <Input type="file" />
          </div>

          <div className="flex items-center space-x-2 mt-4">
            <Checkbox id="declaration" />
            <label htmlFor="declaration" className="text-sm">Saya menyatakan laporan ini benar dan dibuat dengan itikad baik.</label>
          </div>

          <div className="text-center mt-6">
            <Button className="bg-blue-700 hover:bg-blue-800 text-white px-6 py-2 rounded-xl" onClick={() => setSubmitted(true)}>
              Kirim Laporan
            </Button>
          </div>
        </CardContent>
      </Card>
    </motion.div>
  );
}

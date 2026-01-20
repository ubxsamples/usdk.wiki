import React from 'react';
import Layout from '@theme/Layout';

export default function Home() {
  return (
    <Layout description="Urovo 官方 SDK 文档中心 - 支持 POS 与 PDA 设备集成">
      <main className="container mx-auto py-12 px-4">
        <h1 className="text-3xl md:text-4xl font-bold text-center mb-4">
          Urovo 开发者 SDK
        </h1>
        <p className="text-center text-gray-600 mb-10">
          为 Urovo POS 与 PDA 设备快速集成打印、扫描、RFID 功能
        </p>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
          {/* POS */}
          <div className="border rounded-xl p-6 shadow-sm hover:shadow-md transition">
            <h2 className="text-2xl font-semibold mb-4 flex items-center">
              📌 POS 设备
            </h2>
            <ul className="space-y-3">
              <li>
                <a href="/docs/pos/print/java" className="text-blue-600 hover:underline font-medium">
                  🖨️ 打印 - Java (Android)
                </a>
              </li>
              <li>
                <a href="/docs/pos/print/cordova" className="text-blue-600 hover:underline font-medium">
                  🖨️ 打印 - Cordova
                </a>
              </li>
              <li>
                <a href="/docs/pos/scanner/flutter" className="text-blue-600 hover:underline font-medium">
                  🔍 扫描 - Flutter
                </a>
              </li>
            </ul>
          </div>

          {/* PDA */}
          <div className="border rounded-xl p-6 shadow-sm hover:shadow-md transition">
            <h2 className="text-2xl font-semibold mb-4 flex items-center">
              📱 PDA 设备
            </h2>
            <ul className="space-y-3">
              <li>
                <a href="/docs/pda/print/java" className="text-blue-600 hover:underline font-medium">
                  🖨️ 打印 - Java (Android)
                </a>
              </li>
              <li>
                <a href="/docs/pda/print/cordova" className="text-blue-600 hover:underline font-medium">
                  🖨️ 打印 - Cordova
                </a>
              </li>
              <li>
                <a href="/docs/pda/print/flutter" className="text-blue-600 hover:underline font-medium">
                  🖨️ 打印 - Flutter
                </a>
              </li>
              <li>
                <a href="/docs/pda/rfid/java" className="text-blue-600 hover:underline font-medium">
                  📡 RFID - Java
                </a>
              </li>
              <li>
                <a href="/docs/pda/scanner/flutter" className="text-blue-600 hover:underline font-medium">
                  🔍 扫描 - Flutter
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div className="text-center mt-10 text-gray-500">
          需要技术支持？联系 <a href="mailto:sdk-support@urovo.com" className="text-blue-500">sdk-support@urovo.com</a>
        </div>
      </main>
    </Layout>
  );
}
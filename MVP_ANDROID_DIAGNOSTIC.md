# MVP Android — Diagnostic Wi‑Fi + Bluetooth (légitime)

Ce document fournit un squelette **prêt à coder** (Kotlin + Jetpack Compose + MVVM) pour une application de diagnostic réseau locale avec consentement utilisateur.

## 1) Dépendances Gradle (module app)

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.netaudit"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.netaudit"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildFeatures { compose = true }
    composeOptions { kotlinCompilerExtensionVersion = "1.5.14" }
}

dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.2")
    implementation("androidx.compose.ui:ui:1.7.2")
    implementation("androidx.compose.material3:material3:1.2.1")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.6")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.6")
}
```

## 2) AndroidManifest minimal

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

    <application android:label="NetAudit">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
```

## 3) Modèles de données

```kotlin
// model/Models.kt
package com.example.netaudit.model

data class WifiNetwork(
    val ssid: String,
    val bssid: String,
    val rssi: Int,
    val frequency: Int,
)

data class BleDeviceInfo(
    val name: String?,
    val address: String,
    val rssi: Int,
)
```

## 4) ViewModel MVP (données simulées)

```kotlin
// presentation/ScanViewModel.kt
package com.example.netaudit.presentation

import androidx.lifecycle.ViewModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

class ScanViewModel : ViewModel() {
    private val _wifi = MutableStateFlow<List<com.example.netaudit.model.WifiNetwork>>(emptyList())
    val wifi: StateFlow<List<com.example.netaudit.model.WifiNetwork>> = _wifi.asStateFlow()

    private val _ble = MutableStateFlow<List<com.example.netaudit.model.BleDeviceInfo>>(emptyList())
    val ble: StateFlow<List<com.example.netaudit.model.BleDeviceInfo>> = _ble.asStateFlow()

    fun runWifiScan() {
        _wifi.value = listOf(
            com.example.netaudit.model.WifiNetwork("Bureau-5G", "AA:BB:CC:DD:EE:01", -48, 5180),
            com.example.netaudit.model.WifiNetwork("Invites", "AA:BB:CC:DD:EE:02", -64, 2412),
        )
    }

    fun runBleScan() {
        _ble.value = listOf(
            com.example.netaudit.model.BleDeviceInfo("Casque", "11:22:33:44:55:66", -59),
            com.example.netaudit.model.BleDeviceInfo(null, "22:33:44:55:66:77", -72),
        )
    }
}
```

## 5) Écran Compose unique (Wi‑Fi + BLE)

```kotlin
// MainActivity.kt
package com.example.netaudit

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.Divider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.netaudit.presentation.ScanViewModel

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val vm: ScanViewModel = viewModel()
            val wifi by vm.wifi.collectAsState()
            val ble by vm.ble.collectAsState()

            Surface(modifier = Modifier.fillMaxSize(), color = MaterialTheme.colorScheme.background) {
                Column(
                    modifier = Modifier.padding(16.dp),
                    verticalArrangement = Arrangement.spacedBy(10.dp)
                ) {
                    Text("NetAudit — MVP", style = MaterialTheme.typography.headlineSmall)
                    Text("Usage autorisé uniquement avec consentement explicite.")

                    Button(onClick = vm::runWifiScan) { Text("Scanner Wi‑Fi") }
                    LazyColumn(verticalArrangement = Arrangement.spacedBy(6.dp)) {
                        items(wifi) {
                            Text("${it.ssid} (${it.bssid}) • RSSI ${it.rssi} dBm • ${it.frequency} MHz")
                        }
                    }

                    Divider()

                    Button(onClick = vm::runBleScan) { Text("Scanner Bluetooth") }
                    LazyColumn(verticalArrangement = Arrangement.spacedBy(6.dp)) {
                        items(ble) {
                            Text("${it.name ?: "(sans nom)"} (${it.address}) • RSSI ${it.rssi} dBm")
                        }
                    }
                }
            }
        }
    }
}
```

## 6) Étapes suivantes

1. Remplacer les données simulées par des repositories Android (`WifiManager`, `BluetoothLeScanner`).
2. Ajouter la gestion des runtime permissions (API 31+).
3. Persister les résultats dans Room.
4. Générer un rapport JSON/CSV partageable via `FileProvider`.


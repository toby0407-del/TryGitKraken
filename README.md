data class WearableDevice(
    val deviceId: String,
    val batteryLevel: Int,
    val isConnected: Boolean
)

fun checkDeviceStatus(device: WearableDevice): String {
    return if (device.isConnected && device.batteryLevel > 20) {
        "Device ${device.deviceId} is ready."
    } else {
        "Device ${device.deviceId} needs attention."
    }
}# TryGitKraken

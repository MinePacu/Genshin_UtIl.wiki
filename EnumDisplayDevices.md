## 함수
```c#
[DllImport("user32.dll")]
extern bool EnumDisplayDevices(string lpDevice, uint iDevNum, ref DISPLAY_DEVICE lpDisplayDevice, uint dwFlags);
```

## 매개 변수
<table align="center">
  <thead>
    <tr>
      <th>매개 변수</th>
      <th>타입</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">lpDevice</td>
      <td align="center">string(문자열)</td>
      <td>로드할 디스플레이의 문자열입니다.<br/>null이면 iDevNum에 따른 컴퓨터의 디스플레이 정보를 반환합니다.
    </tr>
    <tr>
      <td align="center">iDevNum</td>
      <td align="center">uint (음수 없는 정수)</td>
      <td>로드할 디스플레이의 인덱스입니다.<br/>윈도우는 인덱스를 이용하여 디스플레이를 식별합니다.<br/>예를 들어, 3대의 디스플레이가 있는 경우, 0, 1, 2로 지정합니다.
    </tr>
    <tr>
      <td align="center">lpDisplayDevice</td>
      <td align="center">DISPLAY_DEVICE</td>
      <td>lpDevice 또는 iDevNum에서 지정한 디스플레이 정보를 저장할 객체입니다.<br/>객체의 포인터가 필요하므로 ref 키워드가 필요합니다.
    </tr>
    <tr>
      <td align="center">dwFlags</td>
      <td align="center">int (정수)</td>
      <td>이 플래그를 EDD_GET_DEVICE_INTERFACE_NAME(0x00000001)로 설정하면 모니터 별로 윈도우에 등록된 GUID_DEVINTERFACE_MONITOR 디바이스 인터페이스 문자열을 검색합니다.<br/>이는 lpDisplayDevice에서 반환된 DISPLAY_DEVICE 구조체의 DeviceID 멤버에 비치됩니다.<br/>이 인터페이스 문자열은 SetupAPI 함수와 함께 사용할 수 있으며, GDI 모니터 디바이스와 SetupAPI 모니터 간의 링크 역할을 합니다.</td>
    </tr>
  </tbody>
</table>

## 반환
함수가 디스플레이를 정상적으로 로드하였으면 true, 아니면 false를 반환합니다.<br/>
iDevNum이 디스플레이 갯수와 같거나 많으면 false를 반환합니다.

## 사용법
### 모든 디스플레이 어댑터 로드하기
iDevNum이 0으로 설정된 상태에서 시작하여 함수가 false를 반환할 때까지 iDevNum를 증가시키는 루프에서 이 함수를 호출합니다.<br/>
컴퓨터의 모든 디스플레이 디바이스를 로드하려면 DISPLAY_DEVICE 구조체를 가진 객체에 DISPLAY_DEVICE_ATTACHED_TO_DESKTOP 플래그가 있는 장치만 사용합니다.
```c#
DISPLAY_DEVICE Display = new();
for (int index = 0; EnumDisplayDevices(null, index, ref Display, 0); index++)
{
    if (Display.HasFlag(DISPLAY_DEVICE_ATTACHED_TO_DESKTOP))
    {
        //기타 코드..
    }
}
```

### 모니터 로드하기
먼저 lpDevice가 null인 EnumDisplayDevice를 호출하고, 이 함수에서 반환된 DISPLAY_DEVICE 객체의 Deivice_string를 lpDevice로 하는 EnumDisplayDeivce 함수를 호출합니다. 
```c#
DISPLAY_DEVICE Display = new();
Devmode dev = new();
for (int index = 0; EnumDisplayDevices(null, index, ref Display, 0); index++)
{
    if (Display.HasFlag(DISPLAY_DEVICE_ATTACHED_TO_DESKTOP))
    {
        if (EnumDisplayDevice(Display.Device, -1, ref dev, 0))
        {
            // 기타 코드...
        } 
    }
}
```
# ============================================================
# MODBUS TCP - READ HOLDING REGISTER (FUNCTION CODE 03)
# ============================================================

# --- Configuration ---
$IPAddress = "127.0.0.1"
$Port      = 502
$UnitID    = 0x01

# Modbus protocol address
# Example: 40001 is normally protocol address 0
$StartReg  = 0x0000

# Number of registers to read
$Quantity  = 0x0006


# ============================================================
# BUILD MODBUS TCP REQUEST
# ============================================================

$Request = [byte[]](
    0x00, 0x01,       # Transaction ID
    0x00, 0x00,       # Protocol ID
    0x00, 0x06,       # Length
    $UnitID,          # Unit ID
    0x03,              # Function Code 03

    # Starting Address
    [byte]($StartReg -shr 8),
    [byte]($StartReg -band 0xFF),

    # Quantity
    [byte]($Quantity -shr 8),
    [byte]($Quantity -band 0xFF)
)


$TcpClient = $null
$Stream = $null


try {

    # ========================================================
    # CONNECT TO PLC
    # ========================================================

    Write-Host "Connecting to $IPAddress : $Port ..." -ForegroundColor Yellow

    $TcpClient = New-Object System.Net.Sockets.TcpClient

    $TcpClient.ReceiveTimeout = 5000
    $TcpClient.SendTimeout = 5000

    $TcpClient.Connect($IPAddress, $Port)

    $Stream = $TcpClient.GetStream()

    Write-Host "Connected!" -ForegroundColor Green


    # ========================================================
    # SEND REQUEST
    # ========================================================

    Write-Host ""
    Write-Host "Sending request..." -ForegroundColor Yellow

    $Stream.Write(
        $Request,
        0,
        $Request.Length
    )


    # ========================================================
    # READ RESPONSE
    # ========================================================

    $Buffer = New-Object byte[] 1024

    $BytesRead = $Stream.Read(
        $Buffer,
        0,
        $Buffer.Length
    )


    if ($BytesRead -lt 9) {

        throw "Invalid Modbus response. Only $BytesRead bytes received."

    }


    # ========================================================
    # DISPLAY RAW RESPONSE
    # ========================================================

    Write-Host ""
    Write-Host "Raw Response:" -ForegroundColor Cyan

    for ($x = 0; $x -lt $BytesRead; $x++) {

        Write-Host -NoNewline (
            "{0:X2} " -f $Buffer[$x]
        )

    }

    Write-Host ""
    Write-Host ""


    # ========================================================
    # CHECK FUNCTION CODE
    # ========================================================

    $FunctionCode = [int]$Buffer[7]


    # Check Modbus exception

    if (($FunctionCode -band 0x80) -ne 0) {

        $ExceptionCode = [int]$Buffer[8]

        throw "Modbus Exception Code: $ExceptionCode"

    }


    if ($FunctionCode -ne 3) {

        throw "Unexpected Function Code: $FunctionCode"

    }


    # ========================================================
    # GET BYTE COUNT
    # ========================================================

    $ByteCount = [int]$Buffer[8]


    Write-Host "Function Code : $FunctionCode"
    Write-Host "Byte Count    : $ByteCount"
    Write-Host ""


    # ========================================================
    # READ REGISTER VALUES
    # ========================================================

    for ($i = 0; $i -lt $ByteCount; $i += 2) {

        # High byte
        $HighByte = [int]$Buffer[9 + $i]

        # Low byte
        $LowByte = [int]$Buffer[10 + $i]


        # Combine High Byte + Low Byte
        #
        # Example:
        # High = 0x7F
        # Low  = 0xFF
        #
        # Result = 0x7FFF = 32767

        $Value = (($HighByte * 256) + $LowByte)


        # Calculate register address

        $RegisterNumber = $StartReg + ($i / 2)


        # ====================================================
        # DISPLAY
        # ====================================================

        Write-Host "--------------------------------"

        Write-Host "Register Address : $RegisterNumber"

        Write-Host "High Byte        : $HighByte (0x$($HighByte.ToString('X2')))"

        Write-Host "Low Byte         : $LowByte (0x$($LowByte.ToString('X2')))"

        Write-Host "Value            : $Value" -ForegroundColor Green

    }

}
catch {

    Write-Host ""
    Write-Error "Modbus communication failed:"
    Write-Error $_.Exception.Message

}
finally {

    if ($Stream -ne $null) {

        $Stream.Close()

    }

    if ($TcpClient -ne $null) {

        $TcpClient.Close()

    }

}
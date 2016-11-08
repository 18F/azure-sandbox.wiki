Check if FIPS mode is enabled
`get-item HKLM:system\CurrentControlSet\Control\Lsa\FIPSAlgorithmPolicy`

Turn FIPS mode on
`Set-ItemProperty -Path "HKLM:System\CurrentControlSet\Control\Lsa\FIPSAlgorithmPolicy" -Name
"Enabled" -value 1`
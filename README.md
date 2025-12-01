# UNITEL-SERVICE
# FOR VPHONEOS 
```
resetprop gsm.operator.numeric 45703
resetprop gsm.sim.operator.numeric 45703
resetprop gsm.operator.alpha Unitel
resetprop gsm.sim.operator.alpha Unitel
resetprop gsm.operator.iso-country la
resetprop gsm.sim.operator.iso-country la
resetprop gsm.network.type LTE
resetprop gsm.operator.isroaming false
resetprop gsm.sim.state LOADED
resetprop gsm.current.phone-type 1
resetprop gsm.loc.cid 0
resetprop gsm.loc.lac 0
resetprop gsm.version.baseband "Q_V1_P14,Q_V1_P14,21.258.08.00.030"
resetprop gsm.version.ril-impl "android reference-ril 1.0"
```
# AOTU RUNNING
```
cat > /sdcard/unitel_network_boot.sh << 'EOF'
resetprop gsm.operator.numeric 45703
resetprop gsm.sim.operator.numeric 45703
resetprop gsm.operator.alpha Unitel
resetprop gsm.sim.operator.alpha Unitel
resetprop gsm.operator.iso-country la
resetprop gsm.sim.operator.iso-country la
resetprop gsm.network.type LTE
resetprop gsm.operator.isroaming false
resetprop gsm.sim.state LOADED
resetprop gsm.current.phone-type 1
resetprop gsm.loc.cid 0
resetprop gsm.loc.lac 0
resetprop gsm.version.baseband "Q_V1_P14,Q_V1_P14,21.258.08.00.030"
resetprop gsm.version.ril-impl "android reference-ril 1.0"


echo "✔ Unitel network properties applied successfully."
EOF
```
# NEXT 
```
mkdir -p /data/adb/service.d
cp /sdcard/unitel_network_boot.sh /data/adb/service.d/
chmod 755 /data/adb/service.d/unitel_network_boot.sh
```
# DONE
# CHECK ✅ ✅ ✅ 
```
getprop | grep gsm
```

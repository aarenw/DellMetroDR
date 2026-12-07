# Project Overview
这个项目的目的是测试验证Dell PowerStore Metro CSI Driver 配置对openshift virtualization的支持， 以及现有none DR pv往metro DR环境迁移的测试。
## 平台环境
| 组件 | 版本 | 来源 |
|---|---|---|
| OpenShift Container Platform | 4.20.33 | `clusterversion` |
| OpenShift Virtualization | 4.20.35 | CSV `kubevirt-hyperconverged-operator.v4.20.35` |

### 测试用的namespace
  * powerstore
    powerstore-witness
    Shell-demo          
    siemens-demo

# 测试脚本


# Dell Technical Stack
## 第一次回归测试环境

获取命令见 [1 获取环境.md](./1%20获取环境.md)。

| 组件 | 版本 | 来源 |
|---|---|---|
| OpenShift Container Platform | 4.20.33 | `clusterversion` |
| OpenShift Virtualization | 4.20.35 | CSV `kubevirt-hyperconverged-operator.v4.20.35` |
| Dell CSM Operator | 1.13.3 | CSV `dell-csm-operator-certified.v1.13.3` |
| Dell CSM | v1.18.0 | CSM `powerstore` 的 `spec.version` |
| Dell CSI PowerStore Driver | v2.18.0 | CSM `powerstore` 的注解 `storage.dell.com/CSMOperatorConfigVersion` |
| 已启用的 CSM 模块 | resiliency (podmon) | CSM `powerstore` 的 `spec.modules` |

CSI driver：`csi-powerstore.dellemc.com`（namespace `powerstore`，controller 2 副本，node 3 个）

StorageClass：

| 名称 | Provisioner | VolumeBindingMode | 扩容 |
|---|---|---|---|
| powerstore-metro (default) | csi-powerstore.dellemc.com | Immediate | 支持 |
| powerstore-sc | csi-powerstore.dellemc.com | WaitForFirstConsumer | 支持 |
| powerstore-sc-immediate | csi-powerstore.dellemc.com | Immediate | 支持 |
| hostpath-csi-local | kubevirt.io.hostpath-provisioner | WaitForFirstConsumer | 不支持 |


# IO Performance test
```
fio --name=jitter_test --filename=/dev/vdc --size=10G \
    --ioengine=libaio --direct=1 --rw=randrw --rwmixread=70 --bs=4k \
    --iodepth=32 --numjobs=4 --runtime=60 --time_based --group_reporting \
    --log_avg_msec=10000 \
    --write_bw_log=storage_perf \
    --write_iops_log=storage_perf \
    --write_lat_log=storage_perf \
    --status-interval=10
```    
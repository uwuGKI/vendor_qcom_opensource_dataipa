# SPDX-License-Identifier: GPL-2.0
KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../platform-drivers/*Module.symvers) $(wildcard $(obj)/../platform-drivers/drivers/*/*Module.symvers) $(wildcard $(obj)/../platform-drivers/drivers/*/*/*Module.symvers)
export CONFIG_ARCH_KALAMA := y
export CONFIG_IPA3 := m
obj-y := drivers/platform/msm/

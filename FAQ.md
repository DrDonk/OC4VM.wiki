# Frequently Asked Questions
## VMware Workstation crash
There is a VMware bug that is not directly related to OC4VM but has been seen when running a macOS VM.

To fix it add this line to the VMX file"

`mks.enableVulkanPresentation = "FALSE"`

```
user = "root"
group = "root"
deviceNode="/dev/tellstick"
ignoreControllerConfirmation = "false"
device {
  id = 1
  name = "Bedroom"
  protocol = "sartano"
  model = "codeswitch"
  parameters {
    # Setting 1 2 on the switch
    code = "1000010000"
  }
 }
device {
  id = 2
  name = "Arbetsrum"
  protocol = "sartano"
  model = "codeswitch"
  parameters {
    # Setting 2 1 on the switch
    code = "0100100000"
  }
}

controller {
  id=1
  # name=""
  type=2
  serial="A501IVK7"
}
controller {
  id=2
  # name=""
  type=2
  serial="A703AJQJ"
}
```
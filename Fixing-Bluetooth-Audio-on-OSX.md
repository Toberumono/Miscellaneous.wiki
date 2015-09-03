If your Bluetooth audio experience with recent OSX operating systems is anything like mine, then you've probably already given up and are just using a cable with your nice Bluetooth headphones.  However, never fear.  Copy and paste this magic formula into Terminal, hit enter, then reboot, and it'll hopefully work. (It did for me)

```bash
defaults write com.apple.BluetoothAudioAgent "Apple Bitpool Max (editable)" 80
defaults write com.apple.BluetoothAudioAgent "Apple Bitpool Min (editable)" 48
defaults write com.apple.BluetoothAudioAgent "Apple Initial Bitpool (editable)" 40
defaults write com.apple.BluetoothAudioAgent "Negotiated Bitpool" 58
defaults write com.apple.BluetoothAudioAgent "Negotiated Bitpool Max" 58
defaults write com.apple.BluetoothAudioAgent "Negotiated Bitpool Min" 48
```

This is from this thread: [https://discussions.apple.com/thread/3200456?start=360&tstart=0](https://discussions.apple.com/thread/3200456?start=360&tstart=0).<br>
I call it a magic formula because I have no idea why it works.  However, it worked for me.
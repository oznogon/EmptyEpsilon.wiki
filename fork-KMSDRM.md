EE can run on KMSDRM, but the mouse and keyboard won't work if the user isn't in the `input` group. https://github.com/libsdl-org/SDL/issues/12613

```
sudo usermod -a -G input <username goes here>
sudo reboot now
```

Is this enough to generate screenshots? YES

<img width="800" alt="screenshot_20260108_155551" src="https://github.com/user-attachments/assets/b5ca2d8e-077c-4333-a906-98f781d9d42a" />

- Hooks for automatic navigation between views
- Hooks for automatic input of elements
- Script to navigate between views and interact
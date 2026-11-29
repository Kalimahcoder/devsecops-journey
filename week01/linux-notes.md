Tuan 01: Linux co ban

##Cau truc thu muc:
- /etc: chua file cau hinh he thong
- /var: chua du lieu thay doi nhu log
- /home: thu muc cua nguoi dung
-/tmp: thu muc tam

Hom nay con duoc hoc cac buoc install git, ketnoi VM voi github.com boi ssh key, push 1 file github bang cach:
1. tao git sudo apt update
sudo apt install git -y
git --version

2. khai bao ten va email cho git:
git config --global user.name "Ten cua ban"
git config --global user.email "email-github-cua-ban@example.com"
git config --global init.defaultBranch main
git config --list

3. Tao ssh key(public key)
ssh-keygen -t ed25519 -C "email-github-cua-ban@example.com" 
 
4. Xem khoa cong khai:
cat ~/.ssh/id_ed25519.pub

5. Dan khoa vao github.com:
Mở Firefox trong VM, vào github.com và đăng nhập.
Bấm ảnh đại diện (góc phải trên) → Settings.
Ở menu trái chọn SSH and GPG keys → New SSH key.
Title: gõ Ubuntu VM. Key type: Authentication Key.
Ở ô Key, dán dòng bạn vừa copy bằng Ctrl+V (dán đúng một dòng, không thừa khoảng trắng).
Bấm Add SSH key. Có thể GitHub hỏi mật khẩu hoặc mã 2FA.

6. Kiem tra VM da ket noi duoc github chua:
ssh -T git@github.com
bam yes neu no hoi "Are you sure you want to continue connecting(yes/no/[fingerprint])?
Ban thanh cong khi thay dong sau:
Hi TEN-GITHUB-CUA-BAN! You've successfully authenticated, but GitHub does not provide shell access.

7. Tai repo ve VM
Mở trang repo trên GitHub, bấm nút xanh Code, chọn tab SSH và copy địa chỉ (dạng git@github.com:TEN/devsecops-journey.git).
Trong terminal:
cd ~
git clone git@github.com:TEN-GITHUB-CUA-BAN/devsecops-journey.git
cd devsecops-journey
ls -la

8. Viet ghi chu dau tien va day len github
mkdir filemoitao
nano filemoitao/linux-notes.md
sau khi go noi dung luu bang cltr+o nhan Enter, roi thoat bang ctrl+X

9. Nhap command 
git status
git add .
git commit -m "Add week 1 directory structure notes"
git push

10. lan dau push 
git push -u origin main

11. Nhung lan sau push
git push

12. Kiem tra tren github
Mở Firefox, tải lại trang repo. Bạn sẽ thấy thư mục week01 và file linux-notes.md. Như vậy VM của bạn đã kết nối với GitHub.

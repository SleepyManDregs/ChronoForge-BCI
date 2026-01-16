from cryptography.fernet import Fernet
import os, time, logging

logging.basicConfig(level=logging.INFO)

class SafetyUtils:
    def __init__(self):
        self.key = Fernet.generate_key() if not os.path.exists('key.key') else open('key.key', 'rb').read()
        with open('key.key', 'wb') as f: f.write(self.key)
        self.cipher = Fernet(self.key)

    def encrypt_mem(self, data):
        return self.cipher.encrypt(json.dumps(data).encode())

    def decrypt_mem(self, enc_data):
        return json.loads(self.cipher.decrypt(enc_data).decode())

    def bio_limit(self, heart):
        if heart > 110: 
            logging.warning("High HR—pausing")
            time.sleep(60)
        return heart < 120

    def session_timeout(self, start_time):
        if time.time() - start_time > 3600: return True
        return False

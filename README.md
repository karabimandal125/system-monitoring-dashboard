from flask import Flask, render_template
import psutil

app = Flask(__name__)

@app.route('/')
def index():
    cpu = psutil.cpu_percent()
    memory = psutil.virtual_memory().percent
    disk = psutil.disk_usage('/').percent

    return render_template("index.html", cpu=cpu, memory=memory, disk=disk)

if __name__ == "__main__":
    app.run(debug=True)
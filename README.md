# Flask Cheat Sheet

A comprehensive reference for Flask - a lightweight WSGI web application framework in Python.

---

## Table of Contents
- [Installation and Setup](#installation-and-setup)
- [Basic Application](#basic-application)
- [Routing](#routing)
- [Templates](#templates)
- [Forms](#forms)
- [Database Integration](#database-integration)
- [Authentication](#authentication)
- [Error Handling](#error-handling)
- [File Uploads](#file-uploads)
- [Sessions and Cookies](#sessions-and-cookies)
- [Blueprints](#blueprints)
- [Testing](#testing)
- [Deployment](#deployment)

---

## Installation and Setup

### Installation
```bash
# Create virtual environment
python -m venv flask_env
source flask_env/bin/activate  # On Windows: flask_env\Scripts\activate

# Install Flask
pip install Flask

# Install additional packages
pip install Flask-SQLAlchemy Flask-WTF Flask-Login Flask-Mail

# Create requirements.txt
pip freeze > requirements.txt
```

### Basic Project Structure
```
myapp/
├── app.py
├── config.py
├── requirements.txt
├── templates/
│   ├── base.html
│   └── index.html
├── static/
│   ├── css/
│   ├── js/
│   └── images/
└── instance/
    └── config.py
```

## Basic Application

### Minimal Flask App
```python
# app.py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return '<h1>Hello, World!</h1>'

@app.route('/user/<name>')
def show_user(name):
    return f'<h1>Hello, {name}!</h1>'

if __name__ == '__main__':
    app.run(debug=True)
```

### Application Factory Pattern
```python
# app/__init__.py
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager
from config import Config

db = SQLAlchemy()
login_manager = LoginManager()

def create_app(config_class=Config):
    app = Flask(__name__)
    app.config.from_object(config_class)
    
    # Initialize extensions
    db.init_app(app)
    login_manager.init_app(app)
    login_manager.login_view = 'auth.login'
    login_manager.login_message = 'Please log in to access this page.'
    
    # Register blueprints
    from app.main import bp as main_bp
    app.register_blueprint(main_bp)
    
    from app.auth import bp as auth_bp
    app.register_blueprint(auth_bp, url_prefix='/auth')
    
    return app

# config.py
import os
from dotenv import load_dotenv

basedir = os.path.abspath(os.path.dirname(__file__))
load_dotenv(os.path.join(basedir, '.env'))

class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'hard-to-guess-string'
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or \
        'sqlite:///' + os.path.join(basedir, 'app.db')
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    MAIL_SERVER = os.environ.get('MAIL_SERVER')
    MAIL_PORT = int(os.environ.get('MAIL_PORT') or 587)
    MAIL_USE_TLS = os.environ.get('MAIL_USE_TLS', 'true').lower() in ['true', 'on', '1']
    MAIL_USERNAME = os.environ.get('MAIL_USERNAME')
    MAIL_PASSWORD = os.environ.get('MAIL_PASSWORD')
    POSTS_PER_PAGE = 5
```

## Routing

### Basic Routing
```python
from flask import Flask, request, redirect, url_for

app = Flask(__name__)

# Basic routes
@app.route('/')
def index():
    return 'Home Page'

@app.route('/about')
def about():
    return 'About Page'

# HTTP methods
@app.route('/contact', methods=['GET', 'POST'])
def contact():
    if request.method == 'POST':
        return 'Form submitted!'
    return 'Contact Form'

# URL parameters
@app.route('/user/<username>')
def show_user(username):
    return f'User: {username}'

@app.route('/post/<int:post_id>')
def show_post(post_id):
    return f'Post ID: {post_id}'

# URL with multiple parameters
@app.route('/user/<username>/post/<int:post_id>')
def show_user_post(username, post_id):
    return f'User: {username}, Post: {post_id}'

# Optional parameters
@app.route('/blog/')
@app.route('/blog/<int:page>')
def blog(page=1):
    return f'Blog page: {page}'

# URL building
@app.route('/redirect-to-user')
def redirect_to_user():
    return redirect(url_for('show_user', username='john'))
```

### Advanced Routing
```python
from flask import Flask, request, abort
from werkzeug.routing import BaseConverter

app = Flask(__name__)

# Custom converter
class RegexConverter(BaseConverter):
    def __init__(self, url_map, *items):
        super(RegexConverter, self).__init__(url_map)
        self.regex = items[0]

app.url_map.converters['regex'] = RegexConverter

@app.route('/user/<regex("[a-z]+"):username>')
def show_user_regex(username):
    return f'User: {username}'

# Query parameters
@app.route('/search')
def search():
    query = request.args.get('q', '')
    page = request.args.get('page', 1, type=int)
    return f'Query: {query}, Page: {page}'

# Before/after request handlers
@app.before_request
def before_request():
    print('Before request')

@app.after_request
def after_request(response):
    print('After request')
    return response

# Error handlers
@app.errorhandler(404)
def not_found_error(error):
    return 'Page not found', 404

@app.errorhandler(500)
def internal_error(error):
    return 'Internal server error', 500
```

## Templates

### Jinja2 Templates
```html
<!-- templates/base.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}My Flask App{% endblock %}</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand" href="{{ url_for('index') }}">My App</a>
            <div class="navbar-nav">
                <a class="nav-link" href="{{ url_for('index') }}">Home</a>
                <a class="nav-link" href="{{ url_for('about') }}">About</a>
                {% if current_user.is_authenticated %}
                    <a class="nav-link" href="{{ url_for('logout') }}">Logout</a>
                {% else %}
                    <a class="nav-link" href="{{ url_for('login') }}">Login</a>
                {% endif %}
            </div>
        </div>
    </nav>
    
    <div class="container mt-4">
        {% with messages = get_flashed_messages(with_categories=true) %}
            {% if messages %}
                {% for category, message in messages %}
                    <div class="alert alert-{{ 'danger' if category == 'error' else category }} alert-dismissible fade show">
                        {{ message }}
                        <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                    </div>
                {% endfor %}
            {% endif %}
        {% endwith %}
        
        {% block content %}{% endblock %}
    </div>
</body>
</html>

<!-- templates/index.html -->
{% extends "base.html" %}

{% block title %}Home - {{ super() }}{% endblock %}

{% block content %}
<div class="row">
    <div class="col-md-8">
        <h1>Welcome to My Flask App</h1>
        
        {% if posts %}
            {% for post in posts %}
                <article class="card mb-3">
                    <div class="card-body">
                        <h2 class="card-title">{{ post.title }}</h2>
                        <p class="card-text">{{ post.content[:100] }}...</p>
                        <small class="text-muted">
                            By {{ post.author.username }} on {{ moment(post.timestamp).format('LLLL') }}
                        </small>
                    </div>
                </article>
            {% endfor %}
            
            <!-- Pagination -->
            <nav>
                <ul class="pagination justify-content-center">
                    {% if posts.has_prev %}
                        <li class="page-item">
                            <a class="page-link" href="{{ url_for('index', page=posts.prev_num) }}">Previous</a>
                        </li>
                    {% endif %}
                    {% for page_num in posts.iter_pages() %}
                        {% if page_num %}
                            {% if page_num != posts.page %}
                                <li class="page-item">
                                    <a class="page-link" href="{{ url_for('index', page=page_num) }}">{{ page_num }}</a>
                                </li>
                            {% else %}
                                <li class="page-item active">
                                    <span class="page-link">{{ page_num }}</span>
                                </li>
                            {% endif %}
                        {% else %}
                            <li class="page-item disabled">
                                <span class="page-link">...</span>
                            </li>
                        {% endif %}
                    {% endfor %}
                    {% if posts.has_next %}
                        <li class="page-item">
                            <a class="page-link" href="{{ url_for('index', page=posts.next_num) }}">Next</a>
                        </li>
                    {% endif %}
                </ul>
            </nav>
        {% else %}
            <p>No posts yet.</p>
        {% endif %}
    </div>
    <div class="col-md-4">
        <div class="card">
            <div class="card-header">Recent Posts</div>
            <div class="card-body">
                <!-- Sidebar content -->
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

### Template Functions and Filters
```python
from flask import Flask, render_template
from datetime import datetime
import os

app = Flask(__name__)

# Template filters
@app.template_filter('datetime')
def datetime_filter(value):
    return value.strftime('%Y-%m-%d %H:%M:%S')

@app.template_filter('truncate')
def truncate_filter(text, length=50):
    return text[:length] + '...' if len(text) > length else text

# Template context processors
@app.context_processor
def inject_now():
    return {'now': datetime.now()}

@app.context_processor
def inject_stage_and_region():
    return {
        'stage': os.environ.get('STAGE', 'dev'),
        'region': os.environ.get('REGION', 'local')
    }

# Template functions
@app.template_global()
def format_price(amount):
    return f"${amount:.2f}"

# Using in templates
@app.route('/')
def index():
    posts = [
        {
            'title': 'My First Post',
            'content': 'This is my first blog post content...',
            'timestamp': datetime.now()
        }
    ]
    return render_template('index.html', posts=posts)
```

## Forms

### Flask-WTF Forms
```python
# forms.py
from flask_wtf import FlaskForm
from flask_wtf.file import FileField, FileAllowed
from wtforms import StringField, TextAreaField, PasswordField, BooleanField, SelectField
from wtforms.validators import DataRequired, Email, EqualTo, Length, ValidationError
from app.models import User

class LoginForm(FlaskForm):
    username = StringField('Username', validators=[DataRequired()])
    password = PasswordField('Password', validators=[DataRequired()])
    remember_me = BooleanField('Remember Me')

class RegistrationForm(FlaskForm):
    username = StringField('Username', validators=[DataRequired(), Length(min=4, max=20)])
    email = StringField('Email', validators=[DataRequired(), Email()])
    password = PasswordField('Password', validators=[DataRequired(), Length(min=8)])
    password2 = PasswordField('Repeat Password', validators=[
        DataRequired(),
        EqualTo('password', message='Passwords must match')
    ])
    
    def validate_username(self, username):
        user = User.query.filter_by(username=username.data).first()
        if user is not None:
            raise ValidationError('Please use a different username.')
    
    def validate_email(self, email):
        user = User.query.filter_by(email=email.data).first()
        if user is not None:
            raise ValidationError('Please use a different email address.')

class PostForm(FlaskForm):
    title = StringField('Title', validators=[DataRequired(), Length(min=1, max=100)])
    content = TextAreaField('Content', validators=[DataRequired()])
    category = SelectField('Category', coerce=int)
    image = FileField('Featured Image', validators=[
        FileAllowed(['jpg', 'png', 'jpeg'], 'Images only!')
    ])
    
    def __init__(self, *args, **kwargs):
        super(PostForm, self).__init__(*args, **kwargs)
        from app.models import Category
        self.category.choices = [(c.id, c.name) for c in Category.query.all()]

# Using forms in views
from flask import render_template, redirect, url_for, flash
from flask_login import current_user, login_user, logout_user, login_required

@app.route('/login', methods=['GET', 'POST'])
def login():
    if current_user.is_authenticated:
        return redirect(url_for('index'))
    
    form = LoginForm()
    if form.validate_on_submit():
        user = User.query.filter_by(username=form.username.data).first()
        if user is None or not user.check_password(form.password.data):
            flash('Invalid username or password', 'error')
            return redirect(url_for('login'))
        
        login_user(user, remember=form.remember_me.data)
        next_page = request.args.get('next')
        if not next_page or url_parse(next_page).netloc != '':
            next_page = url_for('index')
        return redirect(next_page)
    
    return render_template('auth/login.html', title='Sign In', form=form)

@app.route('/register', methods=['GET', 'POST'])
def register():
    if current_user.is_authenticated:
        return redirect(url_for('index'))
    
    form = RegistrationForm()
    if form.validate_on_submit():
        user = User(username=form.username.data, email=form.email.data)
        user.set_password(form.password.data)
        db.session.add(user)
        db.session.commit()
        flash('Congratulations, you are now a registered user!', 'success')
        return redirect(url_for('login'))
    
    return render_template('auth/register.html', title='Register', form=form)
```

### Form Templates
```html
<!-- templates/auth/login.html -->
{% extends "base.html" %}

{% block content %}
<div class="row justify-content-center">
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h3>Sign In</h3>
            </div>
            <div class="card-body">
                <form method="POST">
                    {{ form.hidden_tag() }}
                    
                    <div class="mb-3">
                        {{ form.username.label(class="form-label") }}
                        {{ form.username(class="form-control") }}
                        {% if form.username.errors %}
                            {% for error in form.username.errors %}
                                <div class="text-danger">{{ error }}</div>
                            {% endfor %}
                        {% endif %}
                    </div>
                    
                    <div class="mb-3">
                        {{ form.password.label(class="form-label") }}
                        {{ form.password(class="form-control") }}
                        {% if form.password.errors %}
                            {% for error in form.password.errors %}
                                <div class="text-danger">{{ error }}</div>
                            {% endfor %}
                        {% endif %}
                    </div>
                    
                    <div class="mb-3 form-check">
                        {{ form.remember_me(class="form-check-input") }}
                        {{ form.remember_me.label(class="form-check-label") }}
                    </div>
                    
                    <button type="submit" class="btn btn-primary">Sign In</button>
                    <a href="{{ url_for('register') }}" class="btn btn-link">Register</a>
                </form>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

## Database Integration

### SQLAlchemy Models
```python
# models.py
from datetime import datetime
from flask_sqlalchemy import SQLAlchemy
from flask_login import UserMixin
from werkzeug.security import generate_password_hash, check_password_hash
from app import db, login_manager

# Association table for many-to-many relationship
post_tags = db.Table('post_tags',
    db.Column('post_id', db.Integer, db.ForeignKey('post.id'), primary_key=True),
    db.Column('tag_id', db.Integer, db.ForeignKey('tag.id'), primary_key=True)
)

class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False, index=True)
    email = db.Column(db.String(120), unique=True, nullable=False, index=True)
    password_hash = db.Column(db.String(128))
    about_me = db.Column(db.Text)
    last_seen = db.Column(db.DateTime, default=datetime.utcnow)
    posts = db.relationship('Post', backref='author', lazy='dynamic')
    
    def __repr__(self):
        return f'<User {self.username}>'
    
    def set_password(self, password):
        self.password_hash = generate_password_hash(password)
    
    def check_password(self, password):
        return check_password_hash(self.password_hash, password)
    
    def get_posts(self, page=1, per_page=5):
        return self.posts.order_by(Post.timestamp.desc()).paginate(
            page=page, per_page=per_page, error_out=False)

class Post(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(100), nullable=False)
    content = db.Column(db.Text, nullable=False)
    timestamp = db.Column(db.DateTime, index=True, default=datetime.utcnow)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'), nullable=False)
    category_id = db.Column(db.Integer, db.ForeignKey('category.id'))
    tags = db.relationship('Tag', secondary=post_tags, lazy='subquery',
                          backref=db.backref('posts', lazy=True))
    
    def __repr__(self):
        return f'<Post {self.title}>'

class Category(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(50), unique=True, nullable=False)
    posts = db.relationship('Post', backref='category', lazy=True)
    
    def __repr__(self):
        return f'<Category {self.name}>'

class Tag(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(30), unique=True, nullable=False)
    
    def __repr__(self):
        return f'<Tag {self.name}>'

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

# Database operations
@app.before_first_request
def create_tables():
    db.create_all()

# CLI commands
@app.cli.command()
def init_db():
    """Initialize the database."""
    db.create_all()
    print('Initialized the database.')

@app.cli.command()
def seed_db():
    """Seed the database with sample data."""
    # Create categories
    categories = ['Technology', 'Programming', 'Web Development']
    for cat_name in categories:
        if not Category.query.filter_by(name=cat_name).first():
            category = Category(name=cat_name)
            db.session.add(category)
    
    # Create tags
    tags = ['Python', 'Flask', 'JavaScript', 'HTML', 'CSS']
    for tag_name in tags:
        if not Tag.query.filter_by(name=tag_name).first():
            tag = Tag(name=tag_name)
            db.session.add(tag)
    
    db.session.commit()
    print('Database seeded.')
```

### Database Queries
```python
from flask import request
from sqlalchemy import or_, and_, func

# Basic queries
all_users = User.query.all()
user = User.query.get(1)
user = User.query.filter_by(username='john').first()
users = User.query.filter(User.username.like('%john%')).all()

# Pagination
page = request.args.get('page', 1, type=int)
posts = Post.query.order_by(Post.timestamp.desc()).paginate(
    page=page, per_page=5, error_out=False)

# Complex queries
recent_posts = Post.query.join(User).filter(
    Post.timestamp > datetime(2023, 1, 1),
    User.username != 'admin'
).order_by(Post.timestamp.desc()).all()

# Aggregation
post_count = db.session.query(func.count(Post.id)).scalar()
user_post_counts = db.session.query(
    User.username,
    func.count(Post.id).label('post_count')
).join(Post).group_by(User.id).all()

# OR and AND queries
posts = Post.query.filter(
    or_(
        Post.title.contains('Python'),
        Post.content.contains('Flask')
    )
).all()

# Relationship queries
user_with_posts = User.query.options(db.joinedload(User.posts)).get(1)
posts_with_tags = Post.query.options(db.joinedload(Post.tags)).all()

# Raw SQL
result = db.engine.execute(
    "SELECT u.username, COUNT(p.id) as post_count "
    "FROM user u LEFT JOIN post p ON u.id = p.user_id "
    "GROUP BY u.id"
)

# Bulk operations
db.session.query(Post).filter(Post.user_id == 1).update({
    'category_id': 2
})
db.session.commit()
```

## Authentication

### Flask-Login Setup
```python
# models.py
from flask_login import UserMixin

class User(UserMixin, db.Model):
    # ... model fields ...
    
    @property
    def is_active(self):
        return True
    
    @property
    def is_authenticated(self):
        return True
    
    @property
    def is_anonymous(self):
        return False
    
    def get_id(self):
        return str(self.id)

# app.py
from flask_login import LoginManager, login_required, current_user

login_manager = LoginManager()
login_manager.init_app(app)
login_manager.login_view = 'login'
login_manager.login_message = 'Please log in to access this page.'

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

# Protected routes
@app.route('/profile')
@login_required
def profile():
    return render_template('profile.html')

@app.route('/admin')
@login_required
def admin():
    if not current_user.is_admin:
        abort(403)
    return render_template('admin.html')

# Custom decorator
from functools import wraps

def admin_required(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if not current_user.is_authenticated or not current_user.is_admin:
            abort(403)
        return f(*args, **kwargs)
    return decorated_function

@app.route('/admin-only')
@admin_required
def admin_only():
    return 'Admin only content'
```

## Error Handling

### Error Pages
```python
# Error handlers
@app.errorhandler(404)
def not_found_error(error):
    return render_template('errors/404.html'), 404

@app.errorhandler(500)
def internal_error(error):
    db.session.rollback()
    return render_template('errors/500.html'), 500

@app.errorhandler(403)
def forbidden_error(error):
    return render_template('errors/403.html'), 403

# Custom error page
@app.route('/trigger-error')
def trigger_error():
    abort(500)

# Logging
import logging
from logging.handlers import RotatingFileHandler
import os

if not app.debug:
    if not os.path.exists('logs'):
        os.mkdir('logs')
    
    file_handler = RotatingFileHandler('logs/microblog.log', maxBytes=10240, backupCount=10)
    file_handler.setFormatter(logging.Formatter(
        '%(asctime)s %(levelname)s: %(message)s [in %(pathname)s:%(lineno)d]'
    ))
    file_handler.setLevel(logging.INFO)
    app.logger.addHandler(file_handler)
    
    app.logger.setLevel(logging.INFO)
    app.logger.info('Flask application startup')
```

```html
<!-- templates/errors/404.html -->
{% extends "base.html" %}

{% block content %}
<div class="text-center">
    <h1 class="display-1">404</h1>
    <p class="fs-3"><span class="text-danger">Oops!</span> Page not found.</p>
    <p class="lead">The page you're looking for doesn't exist.</p>
    <a href="{{ url_for('index') }}" class="btn btn-primary">Go Home</a>
</div>
{% endblock %}
```

## File Uploads

### File Upload Handling
```python
import os
from werkzeug.utils import secure_filename
from PIL import Image

app.config['UPLOAD_FOLDER'] = 'static/uploads'
app.config['MAX_CONTENT_LENGTH'] = 16 * 1024 * 1024  # 16MB max file size

ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'gif'}

def allowed_file(filename):
    return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

def resize_image(image_path, size=(800, 600)):
    with Image.open(image_path) as img:
        img.thumbnail(size, Image.Resampling.LANCZOS)
        img.save(image_path, optimize=True, quality=85)

@app.route('/upload', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        if 'file' not in request.files:
            flash('No file selected', 'error')
            return redirect(request.url)
        
        file = request.files['file']
        
        if file.filename == '':
            flash('No file selected', 'error')
            return redirect(request.url)
        
        if file and allowed_file(file.filename):
            filename = secure_filename(file.filename)
            
            # Add timestamp to avoid filename conflicts
            name, ext = os.path.splitext(filename)
            filename = f"{name}_{int(time.time())}{ext}"
            
            filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
            file.save(filepath)
            
            # Resize image if it's an image file
            if filename.lower().endswith(('.png', '.jpg', '.jpeg')):
                resize_image(filepath)
            
            flash('File uploaded successfully!', 'success')
            return redirect(url_for('show_upload', filename=filename))
        else:
            flash('Invalid file type', 'error')
    
    return render_template('upload.html')

@app.route('/uploads/<filename>')
def show_upload(filename):
    return render_template('show_upload.html', filename=filename)

# Multiple file upload
@app.route('/upload-multiple', methods=['GET', 'POST'])
def upload_multiple():
    if request.method == 'POST':
        uploaded_files = []
        
        for file in request.files.getlist('files'):
            if file and allowed_file(file.filename):
                filename = secure_filename(file.filename)
                name, ext = os.path.splitext(filename)
                filename = f"{name}_{int(time.time())}{ext}"
                
                filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
                file.save(filepath)
                uploaded_files.append(filename)
        
        if uploaded_files:
            flash(f'Uploaded {len(uploaded_files)} files successfully!', 'success')
        
        return redirect(url_for('index'))
    
    return render_template('upload_multiple.html')
```

## Sessions and Cookies

### Session Management
```python
from flask import session, request, make_response

app.secret_key = 'your-secret-key'

@app.route('/set-session')
def set_session():
    session['username'] = 'john_doe'
    session['theme'] = 'dark'
    session.permanent = True  # Session will last for 31 days by default
    return 'Session variables set!'

@app.route('/get-session')
def get_session():
    username = session.get('username', 'Guest')
    theme = session.get('theme', 'light')
    return f'Username: {username}, Theme: {theme}'

@app.route('/clear-session')
def clear_session():
    session.pop('username', None)
    # Or clear all session data
    session.clear()
    return 'Session cleared!'

# Cookies
@app.route('/set-cookie')
def set_cookie():
    resp = make_response('Cookie set!')
    resp.set_cookie('user_preference', 'dark_mode', max_age=60*60*24*30)  # 30 days
    return resp

@app.route('/get-cookie')
def get_cookie():
    preference = request.cookies.get('user_preference', 'light_mode')
    return f'User preference: {preference}'

@app.route('/delete-cookie')
def delete_cookie():
    resp = make_response('Cookie deleted!')
    resp.set_cookie('user_preference', '', expires=0)
    return resp

# Shopping cart example using sessions
@app.route('/add-to-cart/<int:product_id>')
def add_to_cart(product_id):
    if 'cart' not in session:
        session['cart'] = []
    
    cart = session['cart']
    cart.append(product_id)
    session['cart'] = cart  # Required to update session
    
    flash('Product added to cart!', 'success')
    return redirect(url_for('products'))

@app.route('/cart')
def view_cart():
    cart_items = session.get('cart', [])
    return render_template('cart.html', cart_items=cart_items)
```

## Blueprints

### Blueprint Organization
```python
# app/main/__init__.py
from flask import Blueprint

bp = Blueprint('main', __name__)

from app.main import routes

# app/main/routes.py
from flask import render_template, request, current_app
from app.main import bp
from app.models import Post

@bp.route('/')
@bp.route('/index')
def index():
    page = request.args.get('page', 1, type=int)
    posts = Post.query.order_by(Post.timestamp.desc()).paginate(
        page=page, per_page=current_app.config['POSTS_PER_PAGE'],
        error_out=False)
    return render_template('index.html', posts=posts)

# app/auth/__init__.py
from flask import Blueprint

bp = Blueprint('auth', __name__)

from app.auth import routes

# app/auth/routes.py
from flask import render_template, redirect, url_for, flash, request
from flask_login import login_user, logout_user, current_user
from app.auth import bp
from app.models import User
from app.auth.forms import LoginForm, RegistrationForm

@bp.route('/login', methods=['GET', 'POST'])
def login():
    if current_user.is_authenticated:
        return redirect(url_for('main.index'))
    
    form = LoginForm()
    if form.validate_on_submit():
        user = User.query.filter_by(username=form.username.data).first()
        if user is None or not user.check_password(form.password.data):
            flash('Invalid username or password', 'error')
            return redirect(url_for('auth.login'))
        
        login_user(user, remember=form.remember_me.data)
        next_page = request.args.get('next')
        if not next_page or url_parse(next_page).netloc != '':
            next_page = url_for('main.index')
        return redirect(next_page)
    
    return render_template('auth/login.html', form=form)

# Register blueprint in main app
from app.main import bp as main_bp
app.register_blueprint(main_bp)

from app.auth import bp as auth_bp
app.register_blueprint(auth_bp, url_prefix='/auth')
```

## Testing

### Unit Tests
```python
# tests/test_models.py
import unittest
from app import create_app, db
from app.models import User, Post
from config import Config

class TestConfig(Config):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = 'sqlite://'

class UserModelCase(unittest.TestCase):
    def setUp(self):
        self.app = create_app(TestConfig)
        self.app_context = self.app.app_context()
        self.app_context.push()
        db.create_all()
    
    def tearDown(self):
        db.session.remove()
        db.drop_all()
        self.app_context.pop()
    
    def test_password_hashing(self):
        user = User(username='test', email='test@example.com')
        user.set_password('secret')
        self.assertFalse(user.check_password('wrong'))
        self.assertTrue(user.check_password('secret'))
    
    def test_user_posts(self):
        user = User(username='test', email='test@example.com')
        db.session.add(user)
        db.session.commit()
        
        post = Post(title='Test Post', content='Test content', author=user)
        db.session.add(post)
        db.session.commit()
        
        self.assertEqual(user.posts.count(), 1)
        self.assertEqual(user.posts.first().title, 'Test Post')

# tests/test_routes.py
import unittest
from app import create_app, db
from app.models import User
from config import Config

class TestConfig(Config):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = 'sqlite://'
    WTF_CSRF_ENABLED = False

class FlaskTestCase(unittest.TestCase):
    def setUp(self):
        self.app = create_app(TestConfig)
        self.app_context = self.app.app_context()
        self.app_context.push()
        db.create_all()
        self.client = self.app.test_client()
    
    def tearDown(self):
        db.session.remove()
        db.drop_all()
        self.app_context.pop()
    
    def test_index_page(self):
        response = self.client.get('/')\n        self.assertEqual(response.status_code, 200)\n        self.assertIn(b'Welcome', response.data)\n    \n    def test_login_page(self):
        response = self.client.get('/auth/login')
        self.assertEqual(response.status_code, 200)
        self.assertIn(b'Sign In', response.data)
    
    def test_login_functionality(self):
        # Create test user
        user = User(username='test', email='test@example.com')
        user.set_password('secret')
        db.session.add(user)
        db.session.commit()
        
        # Test login
        response = self.client.post('/auth/login', data={
            'username': 'test',
            'password': 'secret'
        }, follow_redirects=True)
        
        self.assertEqual(response.status_code, 200)

if __name__ == '__main__':
    unittest.main()
```

## Deployment

### Production Configuration
```python
# config.py
import os

class ProductionConfig:
    SECRET_KEY = os.environ.get('SECRET_KEY')
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL')
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    
    # Security
    SSL_REDIRECT = True
    
    # Email
    MAIL_SERVER = os.environ.get('MAIL_SERVER')
    MAIL_PORT = int(os.environ.get('MAIL_PORT') or 587)
    MAIL_USE_TLS = os.environ.get('MAIL_USE_TLS', 'true').lower() in ['true', 'on', '1']
    MAIL_USERNAME = os.environ.get('MAIL_USERNAME')
    MAIL_PASSWORD = os.environ.get('MAIL_PASSWORD')
    
    # Logging
    LOG_TO_STDOUT = os.environ.get('LOG_TO_STDOUT')

# WSGI file for production
# wsgi.py
from app import create_app

app = create_app()

if __name__ == "__main__":
    app.run()

# Gunicorn configuration
# gunicorn_config.py
bind = "0.0.0.0:8000"
workers = 4
worker_class = "gevent"
worker_connections = 1000
max_requests = 1000
max_requests_jitter = 100
preload_app = True
```

### Docker Configuration
```dockerfile
# Dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

ENV FLASK_APP=wsgi.py

EXPOSE 8000

CMD ["gunicorn", "--config", "gunicorn_config.py", "wsgi:app"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      - SECRET_KEY=your-secret-key
      - DATABASE_URL=postgresql://user:password@db:5432/flask_app
    depends_on:
      - db
    volumes:
      - ./app:/app

  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=flask_app
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## Common Patterns

| Pattern | Use Case | Implementation |
|---------|----------|----------------|
| Application Factory | Multiple configurations | `create_app(config)` |
| Blueprint | Modular applications | `Blueprint('name', __name__)` |
| Context Processors | Global template variables | `@app.context_processor` |
| Custom Validators | Form validation | `validate_fieldname(self, field)` |
| Signal Handlers | Event-driven actions | `@signal.connect` |

## Flask Extensions

| Extension | Purpose | Installation |
|-----------|---------|--------------|
| Flask-SQLAlchemy | Database ORM | `pip install Flask-SQLAlchemy` |
| Flask-Login | User session management | `pip install Flask-Login` |
| Flask-WTF | Form handling | `pip install Flask-WTF` |
| Flask-Mail | Email support | `pip install Flask-Mail` |
| Flask-Migrate | Database migrations | `pip install Flask-Migrate` |

---

## Resources
- [Official Flask Documentation](https://flask.palletsprojects.com)
- [Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)
- [Flask Extensions](https://flask.palletsprojects.com/extensions/)
- [Jinja2 Documentation](https://jinja.palletsprojects.com)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org)

---
*Originally compiled from various sources. Contributions welcome!*
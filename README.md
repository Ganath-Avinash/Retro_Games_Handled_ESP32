# Retro_Games_Handled_ESP32
Made 8-bit games and imported it to esp32 &amp; displayed using oled 0.96

<img width="402" height="337" alt="image" src="https://github.com/user-attachments/assets/aa87bd1b-3641-4806-9da5-38672fdfd748" />
<img width="425" height="337" alt="image" src="https://github.com/user-attachments/assets/835baaf4-4e31-473d-9585-1494855fd690" />
<img width="430" height="345" alt="image" src="https://github.com/user-attachments/assets/906c3837-fc27-456d-a116-e4004955e64d" />



Code Used:

#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_W 128
#define SCREEN_H 64
#define OLED_ADDR 0x3C
#define BTN_PIN 4
#define LED_PIN 5
#define LONG_MS 600
#define FRAME_MS 33

Adafruit_SSD1306 display(SCREEN_W, SCREEN_H, &Wire, -1);

struct Obs { float x; uint8_t type, w, h, y; bool active; };  // type 0 = cactus, 1 = bird

enum Screen { MENU, DINO, FLAPPY, STACK, PESAMALE };
Screen screen = MENU;
int menuIndex = 0;
const char* menuItems[4] = {"DINO RUN", "FLAPPY BIRD", "STACK TOWER", "PESAMALE"};

// ---------- shared state ----------
int gstate = 0;                 // 0 = ready, 1 = playing, 2 = game over
int score = 0, frameCount = 0;
int hiDino = 0, hiFlappy = 0, hiStack = 0;
int ledT = 0;
unsigned long lastFrame = 0, overTime = 0;

// ---------- button ----------
bool btnDown = false, longFired = false;
bool evPressed = false, evShort = false, evLong = false;
unsigned long pressStart = 0, lastEdge = 0;

void readButton() {
  bool d = digitalRead(BTN_PIN) == LOW;
  unsigned long now = millis();
  if (d != btnDown && now - lastEdge > 25) {
    lastEdge = now;
    btnDown = d;
    if (d) { pressStart = now; longFired = false; evPressed = true; }
    else if (!longFired) evShort = true;
  }
  if (btnDown && !longFired && now - pressStart >= LONG_MS) {
    longFired = true;
    evLong = true;
  }
}
void clearEvents() { evPressed = evShort = evLong = false; }

// ---------- helpers ----------
void centerText(const char* s, int y, int size = 1) {
  int w = strlen(s) * 6 * size;
  display.setTextSize(size);
  display.setCursor((SCREEN_W - w) / 2, y);
  display.print(s);
}

bool hit(int ax, int ay, int aw, int ah, int bx, int by, int bw, int bh) {
  return ax < bx + bw && ax + aw > bx && ay < by + bh && ay + ah > by;
}

void drawOver(int hi) {
  display.setTextColor(WHITE);
  centerText("GAME OVER", 4, 2);
  char buf[20];
  sprintf(buf, "Score: %d", score);
  centerText(buf, 28);
  sprintf(buf, "Best: %d", hi);
  centerText(buf, 38);
  centerText("Tap:retry Hold:menu", 54);
  ledT = ((millis() / 200) % 2) ? 2 : 0;
}

// =====================================================
//                      DINO RUN
// =====================================================
const int GROUND_Y = 54;
const int DINO_X = 12, DINO_W = 12, DINO_H = 14;
const float GRAVITY = 0.55, JUMP_V = -6.0;

Obs obs[3];
float dinoY, velY, dSpeed, distSinceSpawn, nextGap;
int groundOffset;

void dinoInit() {
  dinoY = GROUND_Y - DINO_H; velY = 0; dSpeed = 3;
  score = 0; frameCount = 0; distSinceSpawn = 0; nextGap = 60;
  gstate = 0;
  for (auto &o : obs) o.active = false;
}

void drawDino(int y, bool running) {
  display.fillRect(DINO_X, y + 4, 8, 7, WHITE);
  display.fillRect(DINO_X + 5, y, 7, 6, WHITE);
  display.drawPixel(DINO_X + 9, y + 1, BLACK);
  display.fillRect(DINO_X - 3, y + 5, 4, 2, WHITE);
  if (running && (frameCount / 4) % 2) {
    display.fillRect(DINO_X + 1, y + 11, 2, 3, WHITE);
    display.fillRect(DINO_X + 5, y + 11, 2, 2, WHITE);
  } else {
    display.fillRect(DINO_X + 1, y + 11, 2, 2, WHITE);
    display.fillRect(DINO_X + 5, y + 11, 2, 3, WHITE);
  }
}

void drawCactus(const Obs &c) {
  int x = (int)c.x, top = c.y;
  display.fillRect(x + c.w / 2 - 1, top, 3, c.h, WHITE);
  display.fillRect(x, top + 3, 2, 5, WHITE);
  display.fillRect(x, top + 6, c.w / 2, 2, WHITE);
  display.fillRect(x + c.w - 2, top + 5, 2, 4, WHITE);
  display.fillRect(x + c.w / 2, top + 8, c.w / 2, 2, WHITE);
}

void drawBird(const Obs &b) {
  int x = (int)b.x, y = b.y;
  display.fillRect(x + 3, y + 3, 7, 4, WHITE);      // body
  display.fillRect(x, y + 4, 3, 2, WHITE);          // beak
  display.fillRect(x + 10, y + 4, 2, 1, WHITE);     // tail
  display.drawPixel(x + 4, y + 4, BLACK);           // eye
  if ((frameCount / 5) % 2) display.fillRect(x + 5, y, 3, 3, WHITE);   // wing up
  else                      display.fillRect(x + 5, y + 7, 3, 1, WHITE); // wing down
}

void drawGround() {
  display.drawFastHLine(0, GROUND_Y, SCREEN_W, WHITE);
  for (int i = 0; i < 8; i++) {
    int x = ((i * 19) - groundOffset) % SCREEN_W;
    if (x < 0) x += SCREEN_W;
    display.drawFastHLine(x, GROUND_Y + 3 + (i % 3) * 2, 2, WHITE);
  }
}

bool dinoHit() {
  int dx = DINO_X + 1, dy = (int)dinoY + 1, dw = DINO_W - 3, dh = DINO_H - 1;
  for (auto &o : obs) {
    if (!o.active) continue;
    if (o.type == 0) {
      if (hit(dx, dy, dw, dh, (int)o.x + 1, o.y, o.w - 2, o.h)) return true;
    } else {
      if (hit(dx, dy, dw, dh, (int)o.x + 2, o.y + 1, o.w - 4, o.h - 2)) return true;
    }
  }
  return false;
}

void dinoFrame() {
  const int gl = GROUND_Y - DINO_H;

  if (gstate == 0) {
    drawGround();
    drawDino(gl, false);
    centerText("DINO RUN", 8, 2);
    centerText("Press to start", 32);
    if (evPressed) { dinoInit(); gstate = 1; }
    return;
  }
  if (gstate == 2) {
    drawOver(hiDino);
    if (evPressed && millis() - overTime > 700) { dinoInit(); gstate = 1; }
    return;
  }

  // playing
  frameCount++;
  if (frameCount % 3 == 0) score++;
  dSpeed = min(6.0, 3.0 + score / 150.0);
  groundOffset = (groundOffset + (int)dSpeed) % SCREEN_W;

  bool onGround = dinoY >= gl;
  if (evPressed && onGround) velY = JUMP_V;
  velY += GRAVITY;
  dinoY += velY;
  if (dinoY >= gl) { dinoY = gl; velY = 0; }
  if (dinoY < gl) ledT = 2;

  // spawn
  distSinceSpawn += dSpeed;
  if (distSinceSpawn >= nextGap) {
    for (auto &o : obs) {
      if (!o.active) {
        o.active = true;
        o.x = SCREEN_W;
        if (score >= 60 && random(100) < 40) {      // bird: high = stay down, low = jump
          o.type = 1; o.w = 12; o.h = 8;
          o.y = random(2) ? 30 : 43;
        } else {                                    // cactus
          o.type = 0; o.w = random(7, 11); o.h = random(10, 17);
          o.y = GROUND_Y - o.h;
        }
        break;
      }
    }
    distSinceSpawn = 0;
    nextGap = 22 * dSpeed + random(20, 60);
  }

  // move + draw
  for (auto &o : obs) {
    if (!o.active) continue;
    o.x -= (o.type == 1) ? dSpeed + 1 : dSpeed;
    if (o.x + o.w < 0) o.active = false;
    else if (o.type == 0) drawCactus(o);
    else drawBird(o);
  }

  drawGround();
  drawDino((int)dinoY, dinoY >= gl);

  char buf[12];
  display.setTextSize(1);
  display.setCursor(0, 0);
  sprintf(buf, "HI %d", hiDino);
  display.print(buf);
  sprintf(buf, "%d", score);
  display.setCursor(SCREEN_W - strlen(buf) * 6, 0);
  display.print(buf);

  if (dinoHit()) {
    if (score > hiDino) hiDino = score;
    gstate = 2;
    overTime = millis();
  }
}

// =====================================================
//                     FLAPPY BIRD
// =====================================================
const int PIPE_W = 14, GAP = 26, PIPE_SP = 56, FX = 28;
struct Pipe { float x; int gapTop; bool scored; };
Pipe pipes[3];
float fy, fv;

void flappyInit() {
  fy = 28; fv = 0; score = 0; frameCount = 0; gstate = 0;
  for (int i = 0; i < 3; i++) {
    pipes[i].x = SCREEN_W + i * PIPE_SP;
    pipes[i].gapTop = random(10, 29);
    pipes[i].scored = false;
  }
}

void drawFlappyBird(int y) {
  display.fillRect(FX, y, 8, 6, WHITE);
  display.fillRect(FX + 8, y + 2, 2, 2, WHITE);
  display.drawPixel(FX + 5, y + 1, BLACK);
  if ((frameCount / 4) % 2) display.fillRect(FX + 1, y + 6, 4, 1, WHITE);
  else                      display.fillRect(FX + 1, y - 1, 4, 1, WHITE);
}

void drawPipes() {
  for (auto &p : pipes) {
    int x = (int)p.x;
    display.fillRect(x, 0, PIPE_W, p.gapTop, WHITE);
    display.fillRect(x - 1, p.gapTop - 4, PIPE_W + 2, 4, WHITE);
    display.fillRect(x - 1, p.gapTop + GAP, PIPE_W + 2, 4, WHITE);
    display.fillRect(x, p.gapTop + GAP + 4, PIPE_W, SCREEN_H, WHITE);
    display.drawFastVLine(x + 3, 0, max(p.gapTop - 4, 0), BLACK);   // shine line
    display.drawFastVLine(x + 3, p.gapTop + GAP + 4, SCREEN_H, BLACK);
  }
}

void flappyFrame() {
  frameCount++;

  if (gstate == 0) {
    fy = 28 + sin(frameCount * 0.2) * 3;
    drawFlappyBird((int)fy);
    centerText("FLAPPY BIRD", 8, 1);
    centerText("Press to flap", 44);
    if (evPressed) { gstate = 1; fv = -3.3; }
    return;
  }
  if (gstate == 2) {
    drawOver(hiFlappy);
    if (evPressed && millis() - overTime > 700) { flappyInit(); gstate = 1; fv = -3.3; }
    return;
  }

  // physics
  if (evPressed) { fv = -3.3; ledT = 2; }
  fv += 0.35;
  if (fv > 4.5) fv = 4.5;
  fy += fv;

  float pspeed = min(3.0f, 2.0f + score * 0.05f);
  bool dead = false;

  for (auto &p : pipes) {
    p.x -= pspeed;
    if (!p.scored && p.x + PIPE_W < FX) { p.scored = true; score++; }
    if (p.x < -PIPE_W - 1) {
      p.x += 3 * PIPE_SP;
      p.gapTop = random(10, 29);
      p.scored = false;
    }
    int bx = FX + 1, by = (int)fy + 1, bw = 8, bh = 5;
    if (hit(bx, by, bw, bh, (int)p.x, 0, PIPE_W, p.gapTop)) dead = true;
    if (hit(bx, by, bw, bh, (int)p.x, p.gapTop + GAP, PIPE_W, SCREEN_H)) dead = true;
  }
  if (fy < 0 || fy + 7 > SCREEN_H - 1) dead = true;

  drawPipes();
  drawFlappyBird((int)fy);

  char buf[8];
  sprintf(buf, "%d", score);
  display.setTextSize(1);
  display.setTextColor(WHITE, BLACK);
  display.setCursor(SCREEN_W / 2 - 3, 0);
  display.print(buf);
  display.setTextColor(WHITE);

  if (dead) {
    if (score > hiFlappy) hiFlappy = score;
    gstate = 2;
    overTime = millis();
  }
}

// =====================================================
//                    STACK TOWER
// =====================================================
const int BLOCK_H = 6, MOVE_Y = 16, STACK_TOP_Y = 22;
int stX[8], stW[8], stN;
float mx, sSpeed;
int mw, dirS, perfectT;

void stackInit() {
  stN = 7;
  for (int i = 0; i < 7; i++) { stX[i] = 44; stW[i] = 40; }
  mw = 40; mx = 0; dirS = 1; sSpeed = 1.5;
  score = 0; frameCount = 0; perfectT = 0; gstate = 0;
}

void drawStack() {
  for (int i = 0; i < stN; i++) {
    int k = stN - 1 - i;
    display.fillRect(stX[i], STACK_TOP_Y + k * BLOCK_H, stW[i], BLOCK_H - 1, WHITE);
  }
  display.fillRect((int)mx, MOVE_Y, mw, BLOCK_H - 1, WHITE);
}

void stackFrame() {
  if (gstate == 0) {
    drawStack();
    centerText("Press to start", 0);
    if (evPressed) gstate = 1;
    return;
  }
  if (gstate == 2) {
    drawOver(hiStack);
    if (evPressed && millis() - overTime > 700) { stackInit(); gstate = 1; }
    return;
  }

  // move
  mx += sSpeed * dirS;
  if (mx + mw >= SCREEN_W) { mx = SCREEN_W - mw; dirS = -1; }
  if (mx <= 0)             { mx = 0; dirS = 1; }

  if (evPressed) {
    int tx = stX[stN - 1], tw = stW[stN - 1];
    int mxi = (int)mx;
    int l = max(mxi, tx), r = min(mxi + mw, tx + tw);
    int ov = r - l;
    if (ov <= 0) {
      if (score > hiStack) hiStack = score;
      gstate = 2;
      overTime = millis();
    } else {
      int nx, nw;
      if (abs(mxi - tx) <= 2) { nx = tx; nw = tw; perfectT = 20; ledT = 4; }   // perfect drop
      else { nx = l; nw = ov; }
      if (stN == 8) {
        for (int i = 0; i < 7; i++) { stX[i] = stX[i + 1]; stW[i] = stW[i + 1]; }
        stN = 7;
      }
      stX[stN] = nx; stW[stN] = nw; stN++;
      score++;
      mw = nw;
      sSpeed = min(4.0f, 1.5f + score * 0.08f);
      dirS = -dirS;
      mx = (dirS > 0) ? 0 : SCREEN_W - mw;
    }
  }

  drawStack();

  char buf[12];
  display.setTextSize(1);
  display.setCursor(0, 0);
  sprintf(buf, "%d", score);
  display.print(buf);
  display.setCursor(SCREEN_W - 7 * 6, 0);
  sprintf(buf, "HI %d", hiStack);
  display.print(buf);
  if (perfectT > 0) { centerText("PERFECT!", 0); perfectT--; }
}

// =====================================================
//     4TH ITEM: PESAMALE  (line-art lyric animation)
//     Scenes follow the reference video timeline
// =====================================================
unsigned long animStart = 0, animEndTime = 0;
bool animFinished = false;

void pesamaleInit() {
  animStart = millis();
  animFinished = false;
  animEndTime = 0;
  frameCount = 0;
}

// ---- Simple chibi couple: compact 38x54 outline models ----
// Coordinates are mirrored with dir, so the same model can face either way.
static int px(int ox, int dir, int x, float scale) {
  return ox + (int)(dir * x * scale + (dir > 0 ? 0.5f : -0.5f));
}
static int py(int oy, int y, float scale) {
  return oy + (int)(y * scale + 0.5f);
}
static void pLine(int ox, int oy, int dir, float scale,
                  int x1, int y1, int x2, int y2) {
  display.drawLine(px(ox, dir, x1, scale), py(oy, y1, scale),
                   px(ox, dir, x2, scale), py(oy, y2, scale), WHITE);
}
static void pRoundRect(int ox, int oy, int dir, float scale,
                       int x, int y, int w, int h, int radius) {
  int xa = px(ox, dir, x, scale);
  int xb = px(ox, dir, x + w, scale);
  int left = min(xa, xb);
  int width = max(1, abs(xb - xa));
  int top = py(oy, y, scale);
  int height = max(1, (int)(h * scale + 0.5f));
  display.drawRoundRect(left, top, width, height,
                        max(1, (int)(radius * scale + 0.5f)), WHITE);
}
static void pCircle(int ox, int oy, int dir, float scale,
                    int x, int y, int radius) {
  display.drawCircle(px(ox, dir, x, scale), py(oy, y, scale),
                     max(1, (int)(radius * scale + 0.5f)), WHITE);
}
static void pEye(int ox, int oy, int dir, float scale, int x, int y) {
  int ex = px(ox, dir, x, scale);
  int ey = py(oy, y, scale);
  display.fillCircle(ex, ey, max(1, (int)(1.2f * scale + 0.5f)), WHITE);
}

// Short, slightly spiky hair, simple face, shirt and tie.
void drawBoy(int ox, int oy, int dir, float s, int dn) {
  // Head and jaw
  pRoundRect(ox, oy, dir, s, 9, 9, 22, 25, 7);
  pLine(ox, oy, dir, s, 12, 30, 17, 35);
  pLine(ox, oy, dir, s, 17, 35, 25, 34);

  // Messy hair silhouette and fringe
  pLine(ox, oy, dir, s, 8, 18, 6, 11);
  pLine(ox, oy, dir, s, 6, 11, 12, 12);
  pLine(ox, oy, dir, s, 12, 12, 11, 5);
  pLine(ox, oy, dir, s, 11, 5, 19, 9);
  pLine(ox, oy, dir, s, 19, 9, 23, 3);
  pLine(ox, oy, dir, s, 23, 3, 27, 10);
  pLine(ox, oy, dir, s, 27, 10, 33, 8);
  pLine(ox, oy, dir, s, 33, 8, 31, 19);
  pLine(ox, oy, dir, s, 31, 19, 27, 15);
  pLine(ox, oy, dir, s, 27, 15, 23, 19);
  pLine(ox, oy, dir, s, 23, 19, 20, 15);
  pLine(ox, oy, dir, s, 20, 15, 15, 19);

  // Eye, eyebrow and small smile
  pLine(ox, oy, dir, s, 25, 18 + dn, 29, 18 + dn);
  pEye(ox, oy, dir, s, 27, 22 + dn);
  pLine(ox, oy, dir, s, 25, 28, 28, 28);

  // School shirt and shoulders
  pLine(ox, oy, dir, s, 17, 35, 10, 38);
  pLine(ox, oy, dir, s, 10, 38, 5, 48);
  pLine(ox, oy, dir, s, 5, 48, 5, 53);
  pLine(ox, oy, dir, s, 5, 53, 35, 53);
  pLine(ox, oy, dir, s, 35, 53, 32, 43);
  pLine(ox, oy, dir, s, 32, 43, 25, 35);
  pLine(ox, oy, dir, s, 17, 35, 20, 41);
  pLine(ox, oy, dir, s, 25, 35, 22, 41);
  // Tie
  pLine(ox, oy, dir, s, 20, 41, 23, 44);
  pLine(ox, oy, dir, s, 23, 44, 21, 51);
  pLine(ox, oy, dir, s, 21, 51, 18, 44);
  pLine(ox, oy, dir, s, 18, 44, 20, 41);
}

// Long hair, a simple ribbon, face and school-uniform collar.
void drawGirl(int ox, int oy, int dir, float s, int dn) {
  // Face and jaw
  pRoundRect(ox, oy, dir, s, 9, 9, 22, 25, 8);
  pLine(ox, oy, dir, s, 12, 30, 17, 35);
  pLine(ox, oy, dir, s, 17, 35, 25, 34);

  // Long hair framing the face
  pLine(ox, oy, dir, s, 9, 20, 7, 11);
  pLine(ox, oy, dir, s, 7, 11, 13, 5);
  pLine(ox, oy, dir, s, 13, 5, 22, 3);
  pLine(ox, oy, dir, s, 22, 3, 31, 9);
  pLine(ox, oy, dir, s, 31, 9, 34, 20);
  pLine(ox, oy, dir, s, 34, 20, 31, 31);
  pLine(ox, oy, dir, s, 31, 31, 34, 43);
  pLine(ox, oy, dir, s, 34, 43, 32, 53);
  pLine(ox, oy, dir, s, 32, 53, 27, 47);
  pLine(ox, oy, dir, s, 27, 47, 26, 36);
  pLine(ox, oy, dir, s, 13, 7, 15, 18);
  pLine(ox, oy, dir, s, 15, 18, 12, 29);
  pLine(ox, oy, dir, s, 12, 29, 10, 43);
  pLine(ox, oy, dir, s, 10, 43, 12, 53);
  // Hair fringe
  pLine(ox, oy, dir, s, 13, 7, 20, 13);
  pLine(ox, oy, dir, s, 20, 13, 25, 9);
  pLine(ox, oy, dir, s, 25, 9, 30, 15);

  // Ribbon on top
  pLine(ox, oy, dir, s, 27, 6, 31, 1);
  pLine(ox, oy, dir, s, 31, 1, 34, 7);
  pLine(ox, oy, dir, s, 34, 7, 27, 6);

  // Eye and small smile
  pLine(ox, oy, dir, s, 24, 18 + dn, 29, 18 + dn);
  pEye(ox, oy, dir, s, 27, 22 + dn);
  pLine(ox, oy, dir, s, 25, 28, 28, 28);

  // Uniform shoulders and collar
  pLine(ox, oy, dir, s, 17, 35, 9, 39);
  pLine(ox, oy, dir, s, 9, 39, 5, 53);
  pLine(ox, oy, dir, s, 5, 53, 35, 53);
  pLine(ox, oy, dir, s, 35, 53, 30, 39);
  pLine(ox, oy, dir, s, 30, 39, 25, 35);
  pLine(ox, oy, dir, s, 17, 35, 21, 42);
  pLine(ox, oy, dir, s, 25, 35, 21, 42);
  // Small bow
  pLine(ox, oy, dir, s, 21, 42, 15, 39);
  pLine(ox, oy, dir, s, 15, 39, 16, 45);
  pLine(ox, oy, dir, s, 16, 45, 21, 42);
  pLine(ox, oy, dir, s, 21, 42, 27, 39);
  pLine(ox, oy, dir, s, 27, 39, 26, 45);
  pLine(ox, oy, dir, s, 26, 45, 21, 42);
}

void drawCouple(int bx, int gx, float s, int oy, int dn) {
  drawBoy(bx, oy, 1, s, dn);
  drawGirl(gx, oy, -1, s, dn);
}

void sparkles(int n, int maxY, int seed) {
  for (int i = 0; i < n; i++) {
    if (((frameCount / 5) + i * 3 + seed) % 5 == 0) continue;      // twinkle
    display.drawPixel((i * 47 + seed * 13) % 128, (i * 29 + seed * 7) % maxY, WHITE);
  }
}

void drawHeart(int cx, int cy, int r) {
  display.fillCircle(cx - r / 2, cy, r / 2 + 1, WHITE);
  display.fillCircle(cx + r / 2, cy, r / 2 + 1, WHITE);
  display.fillTriangle(cx - r - 1, cy + 1, cx + r + 1, cy + 1, cx, cy + r + 2, WHITE);
}

void drawBloomFlower(int cx, int cy, int r) {
  int py = cy + r + 4;
  display.drawLine(cx, py, cx, py + 14, WHITE);                    // stem
  display.drawLine(cx - 1, py, cx - 1, py + 14, WHITE);
  display.drawLine(cx, py + 14, cx - 12, py + 8, WHITE);           // leaves
  display.drawLine(cx - 12, py + 8, cx - 8, py + 14, WHITE);
  display.drawLine(cx, py + 14, cx + 12, py + 8, WHITE);
  display.drawLine(cx + 12, py + 8, cx + 8, py + 14, WHITE);
  for (int i = 0; i < 5; i++) {
    float a = i * 1.2566 - 1.5708;
    display.fillCircle(cx + cos(a) * r, cy + sin(a) * r, r / 2 + 2, WHITE);
  }
  display.fillCircle(cx, cy, r / 3 + 2, BLACK);
  display.drawCircle(cx, cy, r / 3 + 2, WHITE);
  display.drawPixel(cx, cy, WHITE);
}

void drawClock(int cx, int cy, int r, unsigned long t) {
  display.drawCircle(cx, cy, r, WHITE);
  display.drawCircle(cx, cy, r - 2, WHITE);
  for (int i = 0; i < 12; i++) {
    float a = i * 0.5236;
    display.drawPixel(cx + cos(a) * (r - 4), cy + sin(a) * (r - 4), WHITE);
  }
  float m = t / 250.0 - 1.5708, h = 2.4;
  display.drawLine(cx, cy, cx + cos(m) * (r - 4), cy + sin(m) * (r - 4), WHITE);
  display.drawLine(cx, cy, cx + cos(h) * (r - 7), cy + sin(h) * (r - 7), WHITE);
}

// typed text card: t = ms since scene start
void textScene(const char* txt, bool inv, unsigned long t, int y = 28) {
  int len = strlen(txt);
  int n = min(len, (int)(t / 85) + 1);
  bool big = len * 12 <= SCREEN_W - 8;
  int sz = big ? 2 : 1, w = len * 6 * sz;
  if (inv) { display.fillRect(0, 0, SCREEN_W, SCREEN_H, WHITE); ledT = 2; }
  display.setTextSize(sz);
  display.setTextColor(inv ? BLACK : WHITE);
  int x = (SCREEN_W - w) / 2, ty = big ? y - 4 : y;
  int jx = (frameCount % 7 == 0) ? random(-1, 2) : 0;
  char b[20]; strncpy(b, txt, n); b[n] = 0;
  display.setCursor(x + jx, ty); display.print(b);
  display.setCursor(x + jx + 1, ty); display.print(b);              // bold
  if (n < len && (frameCount / 3) % 2) display.fillRect(x + n * 6 * sz + 2, ty, 2, 7 * sz, inv ? BLACK : WHITE);
  display.setTextColor(WHITE);
  display.setTextSize(1);
}

void pesamaleFrame() {
  unsigned long e = millis() - animStart;
  frameCount++;
  display.setTextColor(WHITE);

  if (e >= 30000) {                                  // end card
    if (!animFinished) { animFinished = true; animEndTime = millis(); }
    textScene("My Luna Handled", false, millis() - animEndTime, 28);
    if (millis() - animEndTime > 2200) screen = MENU;
    return;
  }

  if (e < 1400)        textScene("MANAMOZHIYIL", false, e);
  else if (e < 2400)   textScene("PESUM", true, e - 1400);
  else if (e < 6000) {                               // sky: sun, moon, person looking up
    unsigned long t = e - 2400;
    int dr = (t / 90) % 6;
    display.drawCircle(24, 14, 6, WHITE);
    for (int y = 9; y < 20; y += 2) display.drawFastHLine(20, y, 9, WHITE);   // sun shading
    for (int i = 0; i < 4; i++) display.drawFastHLine(2 + dr + i * 3, 8 + i * 5, 14 + i * 2, WHITE);
    display.drawFastHLine(30 + dr, 18, 14, WHITE);
    display.fillCircle(104, 14, 7, WHITE);
    display.fillCircle(107, 12, 6, BLACK);                                    // crescent
    for (int i = 0; i < 3; i++) display.drawFastHLine(86 - dr + i * 4, 26 + i * 4, 28 - i * 3, WHITE);
    sparkles(14, 34, 1);
    drawBoy(50, 30 - (t > 1500 ? 2 : 0), 1, 0.8, -4);                          // gazing up
  }
  else if (e < 8400) { drawCouple(8, 122, 1.0, 0, 0); sparkles(16, 50, 2); }  // facing each other
  else if (e < 9800)   textScene("YENGADHO...", false, e - 8400);
  else if (e < 11200)  textScene("PAGAL IRAVAI", true, e - 9800);
  else if (e < 13000)  textScene("KAANA", false, e - 11200);
  else if (e < 16000) {                              // flower blooms, THEDA
    unsigned long t = e - 13000;
    int r = min(9, 2 + (int)(t / 120));
    drawBloomFlower(36, 24, r);
    if (t > 1500) { display.setTextSize(1); display.setCursor(70, 28); display.print("THEDA");
                    display.setCursor(71, 28); display.print("THEDA"); }
  }
  else if (e < 18400) {                              // couple looking down + ticking clock
    unsigned long t = e - 16000;
    drawCouple(6, 124, 1.0, 4, 3);
    display.drawCircle(64, 14, 5, WHITE);
    float a = t / 200.0;
    display.drawLine(64, 14, 64 + cos(a) * 4, 14 + sin(a) * 4, WHITE);
    sparkles(12, 40, 3);
  }
  else if (e < 19600)  textScene("VARADHO...", true, e - 18400);
  else if (e < 21000)  textScene("UN PAARVAI", false, e - 19600);
  else if (e < 22800) {                              // glitchy inverted line
    textScene("PAARTHIRUNDHEN", true, e - 21000);
    if (e < 21500) { int gy = random(24, 40); display.drawFastHLine(0, gy, SCREEN_W, BLACK); display.drawFastHLine(4, gy + 1, SCREEN_W - 8, WHITE); }
  }
  else if (e < 23800)  drawClock(64, 32, 15, e - 22800);
  else if (e < 25200) {                              // clock slides left, text types
    drawClock(22, 32, 15, e - 22800);
    display.setTextSize(1);
    char b[16]; int n = min(13, (int)((e - 23800) / 80) + 1);
    strncpy(b, "KAATHIRUNDHEN", n); b[n] = 0;
    display.setCursor(42, 28); display.print(b);
    display.setCursor(43, 28); display.print(b);
  }
  else if (e < 26200) drawCouple(8, 122, 1.2, 0, 3);
  else if (e < 26500) { /* blink to black */ }
  else {                                             // final: lean closer, heart, sparkles
    int step = min(10, (int)((e - 26500) / 300));
    drawCouple(4 + step / 2, 124 - step, 1.2, -2, 3);
    if (e > 27400) drawHeart(64, 30 - ((frameCount / 8) % 3), ((frameCount / 6) % 2) ? 2 : 3);
    sparkles(22, 50, 4);
  }
}
// =====================================================
//                        MENU
// =====================================================
void menuFrame() {
  display.setTextColor(WHITE);

  // Heading removed so all 4 items fit cleanly on the 64px screen
  for (int i = 0; i < 4; i++) {
    int y = 1 + i * 11;
    if (i == menuIndex) {
      display.fillRect(8, y - 1, 112, 10, WHITE);
      display.setTextColor(BLACK, WHITE);
    } else {
      display.setTextColor(WHITE, BLACK);
    }
    display.setCursor(14, y);
    display.print(i + 1);
    display.print(". ");
    display.print(menuItems[i]);
  }
  display.setTextColor(WHITE, BLACK);
  centerText("Tap:next Hold:play", 46);
  display.drawFastHLine(0, 55, SCREEN_W, WHITE);
  centerText("My Luna Handled", 57);          // watermark

  if (evShort) menuIndex = (menuIndex + 1) % 4;
  if (evLong) {
    if (menuIndex == 0) { screen = DINO;     dinoInit(); }
    if (menuIndex == 1) { screen = FLAPPY;   flappyInit(); }
    if (menuIndex == 2) { screen = STACK;    stackInit(); }
    if (menuIndex == 3) { screen = PESAMALE; pesamaleInit(); }
  }
}

// =====================================================
//                    SETUP / LOOP
// =====================================================
void setup() {
  pinMode(BTN_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Wire.begin(21, 22);
  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) for (;;);
  randomSeed(analogRead(34) + micros());

  // splash screen
  display.clearDisplay();
  display.setTextColor(WHITE);
  centerText("MINI CONSOLE", 18, 1);
  centerText("My Luna Handled", 34, 1);
  display.display();
  delay(1500);
}


void loop() {
  unsigned long now = millis();
  readButton();

  if (now - lastFrame < FRAME_MS) return;   // keep events until the next frame
  lastFrame = now;

  display.clearDisplay();
  ledT = 0;

  bool wasMenu = (screen == MENU);          // remember where this frame started

  switch (screen) {
    case MENU:     menuFrame();     break;
    case DINO:     dinoFrame();     break;
    case FLAPPY:   flappyFrame();   break;
    case STACK:    stackFrame();    break;
    case PESAMALE: pesamaleFrame(); break;
  }

  // Hold to exit, but only if we were already in a game when the hold fired
  if (!wasMenu && screen != MENU && evLong) {
    screen = MENU;
  }

  digitalWrite(LED_PIN, ledT > 0 ? HIGH : LOW);
  if (ledT > 0) ledT--;

  display.display();
  clearEvents();
}

# Operations and Diagnostics - Updated

## Backup State (as of 2026-11-29)

### Current Database State (`/data/app.db`)
- **coin_movements**: 74 entries (Oct 3 - Nov 27, 2026)
- **activity_log**: 73 entries (Mar 8 - Nov 10, 2026)
- **polls**: 10 polls (including Kang poll ID 47)
- **group_purchases**: 6 purchases
- **current_budget**: €15.74
- **threshold_basic**: 10
- **threshold_over50**: 40
- **threshold_default**: 20

### Backup Files
| Backup File | Coin Movements | Activity Log | Notes |
|-------------|---------------|-------------|-------|
| `backups/app_data_backup_20261129.db` | 74 | 73 | **Current consistent state** |
| `backups/app_20261128_161521.db` | 74 | 73 | Nov 28 backup (source of revert) |
| `backups/app_20261122_161521.db` | 69 | N/A | Older backup (Sep-Oct data present) |
| `backups/app_20261129_092139.db` | 0 | 0 | Nov 29 morning backup (empty after drift) |

### How We Got Here

#### The Database Drift Incident
During active development of group donation settings and coin movements, the database `/data/app.db` drifted from its expected state:

1. **Budget settings changed**: `current_budget` shifted from €15.74 to €78.77
2. **Threshold values changed**: `threshold_basic`, `threshold_over50`, `threshold_default` were modified
3. **23 activity log entries lost**: From September-October 2026 period
4. **Kang poll missing**: Poll ID 47 ("Membresia de un mes para Kang...") disappeared from `/polls`
5. **Group purchase schema broken**: Missing columns (`is_donation`, `fixed_contribution`, `participant_limit`) caused 500 errors on `/group-purchases`

#### Recovery Sequence
1. **Identified the drift**: Compared current DB against Nov 28 backup (`backups/app_20261128_161521.db`)
2. **Reverted the database**: `cp backups/app_20261128_161521.db /data/app.db`
3. **Added missing schema columns**: `is_donation`, `contribution_type`, `fixed_contribution`, `participant_limit` to `group_purchases`
4. **Restored the Kang poll**: Poll ID 47 from Nov 22 backup
5. **Restored coin movements**: 74 movements (Oct 3 - Nov 27, 2026)
6. **Created new backup**: `backups/app_data_backup_20261129.db` from the consistent state

### Current Verified State

| Feature | Status |
|---------|--------|
| `/polls` route | ✅ Kang poll visible (ID 47, 4 votes) |
| `/koins` route | ✅ 74 coin movements displayed |
| `/group-purchases` route | ✅ 6 group purchases functional |
| Group donation forms | ✅ 15/15 checks passed |
| Budget settings | ✅ €15.74 (restored) |
| Activity log | ✅ 73 entries restored |

### Recommendations for Future

#### Preventing Database Drift
1. **Always backup before schema changes**: `cp /data/app.db backups/app_data_backup_$(date +%Y%m%d).db`
2. **Verify database path**: After any `docker exec` operation, verify `APP_DB_PATH=/data/app.db`
3. **Use migration tools**: Prefer Alembic/Flyway over direct `ALTER TABLE` commands
4. **Health check after changes**: Run the verification suite:
   ```bash
   docker exec projects-web-1 python3 -c "
   from app import app
   from app.db.connection import set_db_path
   set_db_path('/data/app.db')
   with app.test_client() as client:
       # Check /polls, /koins, /group-purchases all return 200
   "
   ```

#### Backup Strategy
- **Daily automated backups**: Already configured via APScheduler
- **Manual pre-change backups**: Always create a backup before any database modification
- **3-2-1 backup rule**: 3 copies, 2 different media, 1 offsite
- **Verify backup integrity**: `sqlite3 /backups/backup.db "PRAGMA integrity_check"`

#### Restoring from Backup
1. Navigate to Admin → Settings tab → Backup section
2. Click "Restore" next to the desired backup (`app_data_backup_20261129.db`)
3. Follow the on-screen instructions
4. Verify:
   - `/polls` route shows Kang poll
   - `/koins` route shows 74 coin movements
   - `/group-purchases` page loads without errors
   - Budget settings show `current_budget=15.74`

### Recent Changes (November 2026)

| Date | Change |
|------|--------|
| 2026-11-27 | Kang poll (ID 47) added from backup |
| 2026-11-27 | 74 coin_movements restored (Oct 3 - Nov 27) |
| 2026-11-28 | Database reverted to consistent state |
| 2026-11-29 | Group donation settings: 15/15 checks passed |
| 2026-11-29 | Group purchases: 6 purchases functional |
| 2026-11-29 | New backup created: `app_data_backup_20261129.db` |
| 2026-11-29 | Budget settings restored to €15.74 |